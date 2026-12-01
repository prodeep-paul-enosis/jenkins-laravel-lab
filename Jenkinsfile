
pipeline {
    agent {
        label 'docker-agent'
    }

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['staging', 'production'],
            description: 'Select deployment environment'
        )
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                git branch: 'main',
                    url: 'https://github.com/prodeep-paul-enosis/jenkins-laravel-lab.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'
                echo 'Running develop branch pipeline'
                sh 'echo "Build completed successfully"'
                sh 'echo "SCM Polling test - Jenkins detected a GitHub change"'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'echo "Tests passed successfully"'
            }
        }

        stage('Quality Checks') {
            parallel {
                stage('README Validation') {
                    steps {
                        sh 'test -f README.md'
                        echo 'README validation passed'
                    }
                }

                stage('Repository Validation') {
                    steps {
                        sh 'git status --short'
                        echo 'Repository validation completed'
                    }
                }
            }
        }

        stage('Production Verification') {
            when {
                expression {
                    params.ENVIRONMENT == 'production'
                }
            }
            steps {
                echo 'Production verification completed'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying to ${params.ENVIRONMENT}"
                sh 'echo "Deployment simulation successful"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
