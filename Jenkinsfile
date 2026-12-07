
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out GitHub repository'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
                sh 'cat demo.txt'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
                sh 'test -f demo.txt'
                echo 'Test successful'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Simulating deployment'
                sh 'echo "Application deployed successfully"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline successful'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}
