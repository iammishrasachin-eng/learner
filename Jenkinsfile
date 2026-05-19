pipeline {
    agent any

    stages {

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
         stage('Publish') {
            steps {
                bat 'dotnet publish -c Release -o publish'
            }
        }
        stage('Deploy') {
            steps {
                // Stop IIS
                bat 'iisreset /stop'

                // Copy published files
                bat 'xcopy /E /Y /I publish C:\\inetpub\\weatherapi\\'

                // Start IIS
                bat 'iisreset /start'
    }
}
    }
}