pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                 git(
                    branch: 'Branch1',
                    credentialsId: 'bitbucket-token',
                    url: 'https://bitbucket.org/iammishrasachin_workspace/weatherapi.git'
                )
            }
        }

        stage('Restore') {
            steps {
                bat 'dotnet restore'
            }
        }

        stage('Build') {
            steps {
                bat 'dotnet build --configuration Release'
            }
        }

        stage('Test') {
            steps {
                bat 'dotnet test'
            }
        }
    }
}