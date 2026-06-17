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
                archiveArtifacts artifacts: 'target/*.war',
                fingerprint: true
            }
        }

        stage('Deploy') {
            steps {
                sh 'cd ansible && ansible-playbook -i inventory deploy.yml'
            }
        }
    }
}
