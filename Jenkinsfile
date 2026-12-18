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
                bat 'docker compose up -d --build'
            }
        }
    }
}