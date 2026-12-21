

pipeline {
    agent any

    stages {
        stage('Check Files') {
            steps {
                bat 'dir'
            }
        }

        stage('Execute Python') {
            steps {
                bat '"C:\\Users\\HP\\AppData\\Local\\Python\\bin\\python.exe" app.py'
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
