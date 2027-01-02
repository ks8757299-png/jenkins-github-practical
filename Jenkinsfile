pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Application build started'
                sh 'sleep 5'
                echo 'Application build completed'
            }
        }

        stage('Parallel Testing') {
            parallel {
                stage('Unit Test') {
                    steps {
                        echo 'Unit testing started'
                        sh 'sleep 5'
                        echo 'Unit testing completed'
                    }
                }

                stage('Security Scan') {
                    steps {
                        echo 'Security scanning started'
                        sh 'sleep 5'
                        echo 'Security scanning completed'
                    }
                }

                stage('Code Quality') {
                    steps {
                        echo 'Code quality checking started'
                        sh 'sleep 5'
                        echo 'Code quality checking completed'
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application deployment started'
                echo 'Application deployed successfully'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }

        success {
            echo 'All stages executed successfully'
        }

        failure {
            echo 'Pipeline execution failed'
        }
    }
}
