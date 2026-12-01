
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
                echo "Deploying to development..."
                sh 'echo "Development deployment successful"'
            }
        }

        stage('Production Approval') {
            when {
                branch 'main'
            }
            steps {
                input message: 'Approve deployment to PRODUCTION?',
                      ok: 'Approve Deployment'
            }
        }

        stage('Deploy Production') {
            when {
                branch 'main'
            }
            steps {
                echo "Deploying to production..."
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
