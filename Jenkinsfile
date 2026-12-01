
pipeline {
    agent any

    stages {

        stage('Branch Information') {
            steps {
                echo "Current branch: ${env.BRANCH_NAME}"
                echo "This is a feature branch."
            }
        }

        stage('Build') {
            steps {
                echo "Building feature..."
                sh 'echo "Feature build successful"'
            }
        }

        stage('Test') {
            steps {
                echo "Testing login feature..."
                sh 'echo "Login feature tests passed"'
            }
        }

        stage('Complete') {
            steps {
                echo "Feature branch pipeline completed!"
            }
        }
    }
}
