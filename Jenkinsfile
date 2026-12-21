
pipeline {
    agent any

    stages {
        stage('Execute Python') {
            steps {
                bat '''
                    "C:\\Users\\HP\\AppData\\Local\\Python\\bin\\python.exe" --version
                    "C:\\Users\\HP\\AppData\\Local\\Python\\bin\\python.exe" first.py
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Pipeline completed!'
        }
        failure {
            echo 'FAILURE: Pipeline failed!'
        }
    }
}
