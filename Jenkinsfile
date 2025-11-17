pipeline {
    agent any

    environment {
        MY_VERSION = "1.0.0"
    }

    parameters {
        booleanParam(name: 'EXECUTE_TESTS', defaultValue: true, description: 'Run tests?')
    }

    stages {
        stage('Build') {
            steps {
                echo "Building version ${env.MY_VERSION}"
                bat 'echo build step executed'
            }
        }

        stage('Test') {
            when {
                expression { return params.EXECUTE_TESTS == true }
            }
            steps {
                echo 'Testing...'
                bat 'echo tests passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying...'
                bat 'echo deploy done'
            }
        }
    }

    post {
        success { echo 'Pipeline succeeded!' }
        failure { echo 'Pipeline failed :(' }
        always { echo 'Cleaning up...' }
    }
}
