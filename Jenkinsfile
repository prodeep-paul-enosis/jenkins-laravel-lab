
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
                sh 'echo "Build completed successfully"'
            }
        }

        stage('Development Tests') {
            when {
                branch 'develop'
            }
            steps {
                echo "Running development test suite..."
                sh 'echo "Running development tests"'
                sh 'echo "Development tests passed"'
            }
        }

        stage('Production Tests') {
            when {
                branch 'main'
            }
            steps {
                echo "Running production test suite..."
                sh 'echo "Running full test suite"'
                sh 'echo "Production tests passed"'
            }
        }

        stage('Complete') {
            steps {
                echo "Pipeline completed for ${env.BRANCH_NAME}"
            }
        }
    }
}
