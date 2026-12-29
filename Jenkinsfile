
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
                sh 'ls -la'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t day28-devops-app:jenkins .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh 'docker images day28-devops-app'
            }
        }

        stage('Deploy Application') {
            steps {
                echo 'Deploying application using Docker'
                sh '''
                    docker rm -f day28-devops-cd-container 2>/dev/null || true
                    docker run -d \
                      --name day28-devops-cd-container \
                      -p 8091:80 \
                      day28-devops-app:jenkins
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker inspect -f '{{.State.Running}}' day28-devops-cd-container
                    docker ps --filter name=day28-devops-cd-container
                '''
            }
        }
    }
}


