pipeline {
    agent any

    environment {
        BUCKET_NAME = "s.demo"
    }

    stages {

        stage('Clone Code') {
            steps {
                git 'https://github.com/s-umit-30/static-website.git'
            }
        }

        stage('Build') {
            steps {
                echo "No build required for static website"
            }
        }

        stage('Deploy to S3') {
            steps {
                sh '''
                aws s3 sync . s3://$BUCKET_NAME --delete
                '''
            }
        }
    }

    post {
        success {
            echo "Deployment Successful 🎉"
        }
        failure {
            echo "Deployment Failed ❌"
	}
     }
 }
