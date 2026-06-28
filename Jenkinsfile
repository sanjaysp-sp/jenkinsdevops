pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'sleep 5'
                echo 'This is the Build stage'
            }
        }

        stage('Test') {
            steps {
                sh 'sleep 6'
            }
        }

        stage('Deploy') {
            steps {
                sh 'sleep 10'
            }
        }

        stage('My-stage') {
            steps {
                echo 'My custom stage'
            }
        }
    }
}
