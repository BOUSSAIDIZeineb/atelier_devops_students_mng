pipeline {
    agent any
    tools {
        maven 'M2_HOME' 
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/BOUSSAIDIZeineb/atelier_devops_students_mng.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube-local') {
                    sh """
                        mvn sonar:sonar \
                          -Dsonar.projectKey=atelier_devops_students_mng \
                          -Dsonar.host.url=${SONAR_HOST_URL}
                    """
                }
            }
        }
    }
}
