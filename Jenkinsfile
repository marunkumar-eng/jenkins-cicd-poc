pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    environment {
        AWS_REGION = 'eu-north-1'
        ECR_REGISTRY = '418272767424.dkr.ecr.eu-north-1.amazonaws.com'
        ECR_REPOSITORY = 'jenkins-cicd-poc'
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
    }
}
