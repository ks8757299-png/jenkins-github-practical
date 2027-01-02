pipeline {
    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'testing', 'production'],
            description: 'Select deployment environment'
        )
    }

    agent any

    stages {
        stage('Build') {
            steps {
                echo "Building application for ${params.ENVIRONMENT}"
            }
        }

        stage('Dev Deployment') {
            when {
                expression {
                    params.ENVIRONMENT == 'dev'
                }
            }
            steps {
                echo 'Deploying application to DEV environment'
            }
        }

        stage('Testing Deployment') {
            when {
                expression {
                    params.ENVIRONMENT == 'testing'
                }
            }
            steps {
                echo 'Deploying application to TESTING environment'
            }
        }

        stage('Production Deployment') {
            when {
                expression {
                    params.ENVIRONMENT == 'production'
                }
            }
            steps {
                echo 'Deploying application to PRODUCTION environment'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }
    }
}
