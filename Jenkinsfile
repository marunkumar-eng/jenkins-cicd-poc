pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    environment {
        AWS_REGION = 'eu-north-1'
        ECR_REGISTRY = '123456789012.dkr.ecr.ap-south-1.amazonaws.com'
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
                    export DOCKER_CONFIG="$(mktemp -d)"
                    trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                    aws ecr get-login-password --region "$AWS_REGION" |
                        docker login --username AWS --password-stdin "$ECR_REGISTRY"

                    docker push "$IMAGE_URI"
                '''
                echo "Published ${env.IMAGE_URI}"
            }
        }
    }
}
