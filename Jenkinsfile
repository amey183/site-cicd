pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "<your-dockerhub-username>/site-cicd"
        IMAGE_TAG    = "v${BUILD_NUMBER}"
    }

    stages {
        stage('Fetch Code') {
            steps {
                git branch: 'main', url: 'https://github.com/amey183/site-cicd.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} ."
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh """
                        echo "\$DOCKER_PASS" | docker login -u "\$DOCKER_USER" --password-stdin
                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                    """
                }
            }
        }

        stage('Update Minikube Deployment') {
            steps {
                sh "kubectl set image deployment/site-deploy site-cicd=${DOCKER_IMAGE}:${IMAGE_TAG} --record"
                sh "kubectl rollout status deployment/site-deploy"
            }
        }
    }
}
