pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        AWS_ACCOUNT_ID = '123456789098'
        AWS_REPO_NAME = 'myapp'
        IMAGE_TAG = "${BUILD_NUMBER}"
        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
    }

    stages {

        stage('1. Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/vaibhavkadukar/my-project.git'
            }
        }

        stage('2. Unit Test') {
            steps {
                sh 'npm ci'
                sh 'npm test'
            }
        }

        stage('3. SonarQube Scan') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'sonar-scanner'
                }
            }
        }

        stage('4. Docker Image Build') {
            steps {
                sh '''
                    docker build -t ${ECR_REGISTRY}/${AWS_REPO_NAME}:${IMAGE_TAG} .
                '''
            }
        }

        stage('5. Login to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region ${AWS_REGION} |
                    docker login --username AWS --password-stdin ${ECR_REGISTRY}
                '''
            }
        }

        stage('6. Push Image to ECR') {
            steps {
                sh '''
                    docker push ${ECR_REGISTRY}/${AWS_REPO_NAME}:${IMAGE_TAG}

                    docker tag ${ECR_REGISTRY}/${AWS_REPO_NAME}:${IMAGE_TAG} \
                    ${ECR_REGISTRY}/${AWS_REPO_NAME}:latest

                    docker push ${ECR_REGISTRY}/${AWS_REPO_NAME}:latest
                '''
            }
        }

        stage('7. Kubernetes Deployment') {
            steps {
                sh '''
                    kubectl apply -f deployment.yml
                    kubectl apply -f service.yml

                    kubectl set image deployment/myapp \
                    myapp=${ECR_REGISTRY}/${AWS_REPO_NAME}:${IMAGE_TAG}

                    kubectl rollout status deployment/myapp
                '''
            }
        }
    }
}
