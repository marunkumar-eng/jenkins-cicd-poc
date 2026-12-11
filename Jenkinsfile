pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
    }

    environment {
        AWS_REGION = 'eu-north-1'
        ECR_REGISTRY = '418272767424.dkr.ecr.eu-north-1.amazonaws.com'
        ECR_REPOSITORY = 'jenkins-cicd-poc'

        ECS_CLUSTER = 'jenkins-poc-ec2-cluster'
        ECS_SERVICE = 'jenkins-poc-web-ec2-service'
        ECS_CONTAINER = 'web'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm

                script {
                    def commit = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_URI = "${env.ECR_REGISTRY}/${env.ECR_REPOSITORY}:${commit}-${env.BUILD_NUMBER}"
                }

                echo "Image for this build: ${env.IMAGE_URI}"
            }
        }

        stage('Check build tools') {
            steps {
                sh '''
                    command -v docker >/dev/null || {
                        echo "Docker CLI is missing from the Jenkins agent PATH." >&2
                        exit 127
                    }

                    command -v jq >/dev/null || {
                        echo "Install jq on the Jenkins agent before deploying to ECS." >&2
                        exit 127
                    }

                    docker info >/dev/null
                    aws --version
                '''
            }
        }

        stage('Build Docker image') {
            steps {
                sh 'docker build --tag "$IMAGE_URI" .'
            }
        }

        stage('Test image') {
            steps {
                sh '''
                    docker run --rm --entrypoint sh "$IMAGE_URI" -ec '
                        nginx -t
                        test -s /usr/share/nginx/html/index.html
                    '
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                    set +x
                    DOCKER_CONFIG="$(mktemp -d)"
                    export DOCKER_CONFIG
                    trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                    ecr_password="$(aws ecr get-login-password --region "$AWS_REGION")"
                    printf '%s\\n' "$ecr_password" |
                        docker login --username AWS --password-stdin "$ECR_REGISTRY"
                    unset ecr_password

                    docker push "$IMAGE_URI"
                '''

                echo "Published image: ${env.IMAGE_URI}"
            }
        }

        stage('Deploy to ECS on EC2') {
            steps {
                sh '''#!/usr/bin/env bash
                    set -euo pipefail

                    describe_service() {
                        aws ecs describe-services --region "$AWS_REGION" \\
                            --cluster "$ECS_CLUSTER" --services "$ECS_SERVICE" \\
                            --output json
                    }

                    current_task_definition="$(
                        describe_service | jq -er '
                            .services[0]
                            | select(.status == "ACTIVE" and .desiredCount > 0)
                            | .taskDefinition
                        '
                    )" || {
                        echo "Could not find an active ECS service with at least one desired task." >&2
                        exit 1
                    }

                    task_file="$(mktemp)"
                    trap 'rm -f "$task_file"' EXIT

                    aws ecs describe-task-definition --region "$AWS_REGION" \\
                        --task-definition "$current_task_definition" \\
                        --query taskDefinition --output json |
                        jq -e --arg name "$ECS_CONTAINER" --arg image "$IMAGE_URI" '
                            if ([.containerDefinitions[] | select(.name == $name)] | length) != 1 then
                                error("Expected one ECS container named " + $name)
                            else
                                del(.taskDefinitionArn, .revision, .status,
                                    .requiresAttributes, .compatibilities,
                                    .registeredAt, .registeredBy, .deregisteredAt)
                                | (.containerDefinitions[] | select(.name == $name) | .image) = $image
                            end
                        ' > "$task_file"

                    new_task_definition="$(
                        aws ecs register-task-definition --region "$AWS_REGION" \\
                            --cli-input-json "file://$task_file" \\
                            --query 'taskDefinition.taskDefinitionArn' --output text
                    )"

                    aws ecs update-service --region "$AWS_REGION" \\
                        --cluster "$ECS_CLUSTER" --service "$ECS_SERVICE" \\
                        --task-definition "$new_task_definition" >/dev/null

                    echo "Waiting for ECS revision: $new_task_definition"
                    aws ecs wait services-stable --region "$AWS_REGION" \\
                        --cluster "$ECS_CLUSTER" --services "$ECS_SERVICE"

                    deployed_task_definition="$(
                        describe_service | jq -er '
                            .services[0]
                            | select(.runningCount > 0 and .runningCount == .desiredCount)
                            | .taskDefinition
                        '
                    )"

                    if [[ "$deployed_task_definition" != "$new_task_definition" ]]; then
                        echo "ECS stabilized on a different revision: $deployed_task_definition" >&2
                        exit 1
                    fi

                    echo "Deployed image: $IMAGE_URI"
                    echo "Running ECS revision: $new_task_definition"
                '''
            }
        }
    }
}
