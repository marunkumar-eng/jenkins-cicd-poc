pipeline {
    agent any

    environment {
        AWS_REGION = 'eu-north-1'
        ECR_REGISTRY = '418272767424.dkr.ecr.eu-north-1.amazonaws.com'
        ECR_REPOSITORY = 'jenkins-cicd-poc'
        ECS_CLUSTER = 'test-job'
        ECS_SERVICE = 'jenkins-poc-web-ec2-service-z2duzcai'
        ECS_CONTAINER = 'web'
        NOTIFY_EMAIL = 'marunkumar@griddynamics.com'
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
            }
        }

        stage('Check build tools') {
            steps {
                sh '''
                    docker info >/dev/null
                    aws --version
                    jq --version
                '''
            }
        }

        stage('Build Docker image') {
            steps {
                sh 'docker build --tag "$IMAGE_URI" .'
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''#!/usr/bin/env bash
                    set -euo pipefail

                    DOCKER_CONFIG="$(mktemp -d)"
                    export DOCKER_CONFIG
                    trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                    aws ecr get-login-password --region "$AWS_REGION" |
                        docker login --username AWS --password-stdin "$ECR_REGISTRY"

                    docker push "$IMAGE_URI"
                    echo "Published image: $IMAGE_URI"
                '''
            }
        }

        stage('Deploy to ECS on EC2') {
            steps {
                sh '''#!/usr/bin/env bash
                    set -euo pipefail

                    current_revision="$(
                        aws ecs describe-services \\
                            --region "$AWS_REGION" \\
                            --cluster "$ECS_CLUSTER" \\
                            --services "$ECS_SERVICE" \\
                            --output json |
                        jq -er '
                            .services[0]
                            | select(.status == "ACTIVE" and .desiredCount > 0)
                            | .taskDefinition
                        '
                    )"

                    task_file="$(mktemp)"
                    trap 'rm -f "$task_file"' EXIT

                    aws ecs describe-task-definition \\
                        --region "$AWS_REGION" \\
                        --task-definition "$current_revision" \\
                        --query taskDefinition \\
                        --output json |
                    jq -e \\
                        --arg container "$ECS_CONTAINER" \\
                        --arg image "$IMAGE_URI" '
                        if ([.containerDefinitions[]
                            | select(.name == $container)] | length) != 1 then
                            error("Expected one container named " + $container)
                        else
                            del(.taskDefinitionArn, .revision, .status,
                                .requiresAttributes, .compatibilities,
                                .registeredAt, .registeredBy, .deregisteredAt)
                            | (.containerDefinitions[]
                                | select(.name == $container)
                                | .image) = $image
                        end
                    ' > "$task_file"

                    new_revision="$(
                        aws ecs register-task-definition \\
                            --region "$AWS_REGION" \\
                            --cli-input-json "file://$task_file" \\
                            --query 'taskDefinition.taskDefinitionArn' \\
                            --output text
                    )"

                    aws ecs update-service \\
                        --region "$AWS_REGION" \\
                        --cluster "$ECS_CLUSTER" \\
                        --service "$ECS_SERVICE" \\
                        --task-definition "$new_revision" >/dev/null

                    echo "ECS deployment requested: $new_revision"
                    echo "Image: $IMAGE_URI"
                '''
            }
        }
    }

    post {
        always {
            emailext(
                from: env.NOTIFY_EMAIL,
                to: env.NOTIFY_EMAIL,
                subject: "${currentBuild.currentResult}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                mimeType: 'text/plain',
                body: """Jenkins build completed.

Result: ${currentBuild.currentResult}
Job: ${env.JOB_NAME}
Build number: ${env.BUILD_NUMBER}

AWS region: ${env.AWS_REGION}
ECS cluster: ${env.ECS_CLUSTER}
ECS service: ${env.ECS_SERVICE}
Image: ${env.IMAGE_URI ?: 'Image tag not generated'}

SUCCESS indicates that AWS accepted the ECS deployment request.
Check ECS service events for the rollout result.

Build details: ${env.BUILD_URL}
Console output: ${env.BUILD_URL}console
"""
            )
        }
    }
}
