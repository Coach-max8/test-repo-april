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
                sudo cp index.html /var/www/html/
                sudo systemctl restart apache2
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
