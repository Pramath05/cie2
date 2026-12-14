pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Build completed successfully'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                bat 'exit /b 1'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'SonarQube analysis'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Docker build'
            }
        }
    }
}
