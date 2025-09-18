pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build') {
      steps {
        echo "Building... (this is a demo build triggered by webhook)"
      }
    }
    stage('Test') {
      steps {
        echo "Running tests... (demo)"
      }
    }
  }

  post {
    success { echo "Pipeline succeeded" }
    failure { echo "Pipeline failed" }
  }
}

