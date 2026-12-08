pipelines{
  agent any
  tools {maven 'Mavan-3.9'}
  stages{
    stage('Checkout'){
      steps{
        git branch: 'main',
          url: 'https://github.com/Kadar5692/maven-jenkins-project.git'
      }
    }
    stage('clean'){
      steps{
        sh 'mvn clean'
      }
    }
     stage('compile'){
      steps{
        sh 'mvn compile'
      }
    }
     stage('test'){
      steps{
        sh 'mvn test'
      }
    }
     stage('package'){
      steps{
        sh 'mvn package'
      }
    }
     stage('install'){
      steps{
        sh 'mvn install'
      }
    }
  }
}
