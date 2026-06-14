pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t flask-devops .'
            }
        }

        stage('Deploy') {
            steps {
                bat 'docker run -d -p 5000:5000 flask-devops'
            }
        }
    }
}
