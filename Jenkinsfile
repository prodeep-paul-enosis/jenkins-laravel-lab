
pipeline {
    agent any

    environment {
        APP_NAME = 'Laravel Application'
    }

    stages {

        stage('Checkout') {
            steps {
                echo "Building branch: ${env.BRANCH_NAME}"
            }
        }

        stage('Configure Environment') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        env.APP_ENVIRONMENT = 'production'
                        env.DEBUG_MODE = 'false'
                    } else if (env.BRANCH_NAME == 'develop') {
                        env.APP_ENVIRONMENT = 'development'
                        env.DEBUG_MODE = 'true'
                    }
                }

                echo "Application: ${env.APP_NAME}"
                echo "Environment: ${env.APP_ENVIRONMENT}"
                echo "Debug Mode: ${env.DEBUG_MODE}"
            }
        }

        stage('Build') {
            steps {
                echo "Building ${env.APP_NAME}"
                echo "Target environment: ${env.APP_ENVIRONMENT}"
            }
        }

        stage('Complete') {
            steps {
                echo "Pipeline completed for ${env.BRANCH_NAME}"
            }
        }
    }
}
