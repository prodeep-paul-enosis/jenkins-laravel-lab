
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

        stage('Test') {
            steps {
                echo "Running tests..."
                sh 'echo "Tests passed"'
            }
        }

        stage('Deploy Development') {
            when {
                branch 'develop'
            }
            steps {
                echo "Deploying to DEVELOPMENT server..."
                sh 'echo "Target: development.example.com"'
                sh 'echo "Development deployment successful"'
            }
        }

        stage('Deploy Production') {
            when {
                branch 'main'
            }
            steps {
                echo "Deploying to PRODUCTION server..."
                sh 'echo "Target: production.example.com"'
                sh 'echo "Production deployment successful"'
            }
        }

        stage('Complete') {
            steps {
                echo "Pipeline completed for ${env.BRANCH_NAME}"
            }
        }
    }
}
