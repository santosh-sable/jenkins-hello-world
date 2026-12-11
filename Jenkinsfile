pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps {
        echo 'Checking out source code from GitHub'
        checkout scm
      }
    }

    stage('Maven Version') {
      steps {
        sh 'mvn --version'
      }
    }

    stage('Clean') {
      steps {
        echo 'Cleaning previous build files'
        sh 'mvn clean'
      }
    }

    stage('Compile') {
      steps {
        echo 'Compiling the Java application'
        sh 'mvn compile'
      }
    }

    stage('Build') {
      steps {
        echo 'Packaging the application'
        sh 'mvn package -DskipTests=true'
      }
    }

    stage('Test') {
      post {
        always {
          junit(testResults: 'target/surefire-reports/TEST-*.xml', allowEmptyResults: false)
        }

      }
      steps {
        echo 'Running unit tests'
        sh 'mvn test'
      }
    }

    stage('Archive Artifacts') {
      steps {
        echo 'Archiving generated JAR files'
        archiveArtifacts(artifacts: 'target/*.jar', fingerprint: true)
      }
    }

  }
  tools {
    maven 'm398'
  }
  post {
    success {
      echo 'Pipeline completed successfully!'
    }

    failure {
      echo 'Pipeline failed. Check the Console Output.'
    }

    always {
      echo 'Pipeline execution completed.'
    }

  }
  options {
    timestamps()
    disableConcurrentBuilds()
  }
}