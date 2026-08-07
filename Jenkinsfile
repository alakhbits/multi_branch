pipeline {
    environment {
        registry = "hub.docker.io/app"
        dockerImage=''
    }
    agent any

  //  def image
    stages {
        stage('code from SCM') {
            steps {
              git branch: 'main', credentialsId: 'gitkey', url: 'git@github.com:alakhbits/spring_test.git'  
            }
        }
        stage('build') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('build image') {
            steps {
                script {
                    dockerImage=docker.build registry + "$BUILD_NUMBER"
                }
            }
        }
    }
}
