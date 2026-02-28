pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {

        stage('Clone') {
            steps {
                git branch: 'main',
                credentialsId: 'jenkins-github',
                url: 'https://github.com/thlibiranim/timesheet-devops.git'
            }
        }

        stage('Build Maven') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t thlibi/spring-k8s-app:latest .'
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'docker push thlibi/spring-k8s-app:latest'
            }
        }

        stage('Deploy to K8s') {
            steps {
                sh 'kubectl apply -f k8s/'
            }
        }
    }
}
