pipeline {
    agent any
    stages {
        stage('code from SCM') {
            steps {
                git branch: 'main', credentialsId: 'gitkey', url: 'git@github.com:alakhbits/spring_test.git'
            }
        }
        stage('mvn build') {
            steps {
                sh 'mvn -B -DskipTests clean package'
            }
        }
        stage('achive artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                    fingerprint: true,
                    onlyIfSuccessful: true
            }
        }
        stage('unit test') {
            steps {
                sh 'mvn test'
                junit 'target/surefire-reports/*.xml'
            }
        }
        stage ('code coverage') {
            steps {
                jacoco()
            }
        }
        stage('Sonar Analysis') {
            steps {
                sh '''mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                    -Dsonar.projectKey=alakh-sonar \
                    -Dsonar.projectName='alakh-sonar' \
                    -Dsonar.host.url=http://23.22.41.214:9000 \
                    -Dsonar.token=sqp_7bee21198d10077e6d3c62ea4b2680cd98c021ad'''
            }
        }
    }
}
