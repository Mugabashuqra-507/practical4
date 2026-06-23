pipeline {
    agent any // Tells Jenkins to run this pipeline on any available machine

    stages {
        stage('Build') {
            steps {
                echo 'Compiling the application code...' 
            }
        }
        stage('Test') {
            steps {
                echo 'Running automated tests...' 
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying application to the server...' 
            }
        }
    }
}
