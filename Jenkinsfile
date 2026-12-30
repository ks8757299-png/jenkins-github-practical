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
                echo 'Application Build Started'
            }
        }

        stage('Test') {
            steps {
                echo 'Application Testing Completed'
            }
        }
    }
}
