pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Pulling code from GitHub...'
            }
        }
        stage('Build') {
            steps {
                echo 'Building Docker Image...'
                sh 'docker build -t business-app:v1 .'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Application deployed successfully.'
            }
        }
    }
}
