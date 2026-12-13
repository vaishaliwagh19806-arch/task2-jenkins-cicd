
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Docker Image'
                sh 'docker build -t task2-app .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Docker Image'
                sh 'docker image inspect task2-app'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'
                sh 'docker rm -f task2-app || true'
                sh 'docker run -d --name task2-app -p 8081:80 task2-app'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Completed Successfully!'
        }
        failure {
            echo 'CI/CD Pipeline Failed!'
        }
    }
}
