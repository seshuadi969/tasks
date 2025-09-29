pipeline {
    agent any

    environment {
        IMAGE_NAME = "your-dockerhub-username/tasks-app"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/seshuadi969/tasks.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    // docker.build() requires Docker Pipeline plugin
                    def app = docker.build("${IMAGE_NAME}:latest")
                }
            }
        }

        stage('Push to DockerHub') {
            steps {
                script {
                    withDockerRegistry([credentialsId: 'dockerhub-creds', url: '']) {
                        docker.image("${IMAGE_NAME}:latest").push()
                    }
                }
            }
        }
    }
}

