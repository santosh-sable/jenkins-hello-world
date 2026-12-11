
pipeline {
    agent any

    tools {
        maven "M398"
    }

    stages {

        stage('Echo Version') {
            steps {
                sh 'echo "Print Maven Version"'
                sh 'mvn -version'
            }
        }

        stage('Build') {
            steps {
                // Get source code from Gitea repository
               // git branch: 'main',
                 //   url: 'http://139.84.159.194:5555/dasher-org/jenkins-hello-world.git'

                // Run Maven package command
                sh 'mvn clean package -DskipTests=true'
            }
        }

        stage('Unit Test') {
            steps {
                script {
                    for (int i = 0; i < 60; i++) {
                        echo "${i + 1}"
                        sleep 1
                    }

                    sh 'mvn test'
                }
            }
        }
    }
}
