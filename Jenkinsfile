pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/Coach-max8/test-repo-april.git'
            }
        }

        stage('Backup to S3') {
            steps {
                sh '''
                zip -r backup.zip index.html
                aws s3 cp backup.zip s3://devops-ci-cd-bucket-yourname/
                '''
            }
        }

        stage('Deploy to Apache') {
            steps {
                sh '''
                sudo cp index.html /var/www/html/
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
