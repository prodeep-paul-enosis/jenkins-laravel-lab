
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo "Building branch: ${env.BRANCH_NAME}"
            }
        }

        stage('Build') {
            steps {
                echo "Building Laravel application..."
            }
        }

        stage('Development Pipeline') {
            when {
                branch 'develop'
            }
            steps {
                echo "Running development-specific tasks"
                echo "Environment: DEVELOPMENT"
            }
        }

        stage('Production Pipeline') {
            when {
                branch 'main'
            }
            steps {
                echo "Running production-specific tasks"
                echo "Environment: PRODUCTION"
            }
        }

        stage('Complete') {
            steps {
                echo "Pipeline completed for ${env.BRANCH_NAME}"
            }
        }
    }
}
