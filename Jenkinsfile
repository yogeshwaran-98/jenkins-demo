
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo "Branch: ${env.BRANCH_NAME}"
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building ${env.BRANCH_NAME}"
                sh 'echo "Application build completed"'
            }
        }

        stage('Test') {
            steps {
                echo "Testing ${env.BRANCH_NAME}"
                sh 'echo "Tests passed"'
            }
        }

        stage('Deploy') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        echo 'Production deployment simulation'
                    } else if (env.BRANCH_NAME == 'develop') {
                        echo 'Development deployment simulation'
                    } else {
                        echo 'Feature branch deployment simulation'
                    }
                }
            }
        }
    }
}
