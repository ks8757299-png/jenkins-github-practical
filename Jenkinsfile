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
        stage('Checkout') {
            steps {
                echo 'Repository checkout successful'
                sh 'pwd'
                sh 'ls -l'
            }
        }

        stage('Build') {
            steps {
                echo "Build started for ${params.ENVIRONMENT} environment"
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

        stage('Archive Artifact') {
            steps {
                sh "echo 'Build completed for ${params.ENVIRONMENT}' > build-info.txt"
                archiveArtifacts artifacts: 'build-info.txt', fingerprint: true
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }

        success {
            echo 'Pipeline executed successfully'
        }

        failure {
            echo 'Pipeline execution failed'
        }
    }
}
