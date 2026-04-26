pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/Coach-max8/test-repo-april.git'
            }
        }

        stage('Deploy to Apache') {
            steps {
                sh '''
                ls -l
                cp ./index.html /var/www/html/
                '''
            }
        }
    }

    post {
        success {
            echo "Deployment Success"
        }
        failure {
            echo "Deployment Failed"
        }
    }
}
