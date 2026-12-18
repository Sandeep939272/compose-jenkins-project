
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Docker') {
            steps {
                bat '''
                    docker --version
                    docker compose version
                '''
            }
        }

        stage('Build and Deploy') {
            steps {
                bat '"C:/Users/SANDEEP/AppData/Local/Programs/DockerDesktop/resources/bin/docker-compose.exe" up -d --build'
            }
        }
    }
}
