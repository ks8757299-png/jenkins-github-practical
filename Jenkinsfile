pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Repository checkout successful'
                sh 'pwd'
                sh 'ls -l'
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage executed'
            }
        }

        stage('Test') {
            steps {
                echo 'Test stage executed'
            }
        }

        stage('Use Credentials') {
            steps {
                withCredentials([string(credentialsId: 'my-secret', variable: 'MY_SECRET')]) {
                    sh 'echo "Credential successfully accessed"'
                    sh 'test -n "$MY_SECRET" && echo "Secret is available"'
                }
            }
        }
    }
}
