pipeline{
    agent any
    stages{
        stage('Checkout'){
            steps{
                checkout scm
            }
        }
        stage('build and deploy'){
            steps{
                bat 'docker compose up -d --build'
            }
        }
    }
}