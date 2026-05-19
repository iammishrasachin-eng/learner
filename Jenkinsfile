pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git branch: 'branch1',
                credentialsId:'bitbucket-cred'
                url: 'https://bitbucket.org/iammishrasachin_workspace/weatherapi.git'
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