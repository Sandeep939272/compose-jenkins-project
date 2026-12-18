pipeline{
    agent any
    stages{
        stage('Checkout'){
            steps{
                checkout scm
            }
        }
        stage('chcek docker'){
            steps{
                bat'''
                where.exe docker
                docker --version
                docker compose version
                '''
            }

        }
        stage('build and deploy'){
            steps{
                bat '"C:\Users\SANDEEP\AppData\Local\Programs\DockerDesktop\resources\bin\docker-compose.exe" up -d --build'
            }
        }
    }
}