pipeline {
    agent any

    tools {
        maven 'maven'
    }

    stages {
	 stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/varshinimishra123/webapp5.git'
            }
        }

	
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Archive') {
            steps {
               sh 'mvn test'
            }
        }

        stage('Deploy') {
            steps {
                sh 'mvn test'
            }
        }
    }
}
