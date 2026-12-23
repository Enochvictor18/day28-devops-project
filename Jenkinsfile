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
    }
}
