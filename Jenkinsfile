pipeline {
  agent none

  stages {

    stage('Back-end') {
      agent {
        docker { image 'maven:3.8.1-adoptopenjdk-11' }
      }
      steps {
        checkout scm
        dir('backend') {
          sh 'mvn clean package'
          sh 'java -cp target/classes com.example.App'
        }
      }
    }

    stage('Front-end') {
      agent {
        docker { image 'node:16-alpine' }
      }
      steps {
        checkout scm
        dir('frontend') {
          sh 'npm install'
          sh 'node index.js'
        }
      }
    }

  }
}

