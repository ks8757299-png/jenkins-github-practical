pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Build process started'
                sh 'exit 1'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }

        success {
            echo 'Pipeline successful'
        }

        failure {
            echo 'Pipeline failed. Please check the error.'
        }
    }
}
