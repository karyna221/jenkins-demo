pipeline {
    agent any

    environment {
        JAVA_HOME = '/usr/lib/jvm/java-11-openjdk-amd64'
        PATH = "${JAVA_HOME}/bin:${env.PATH}"
    }

    triggers {
        pollSCM '* * * * *'
    }

    stages {
        stage('Build') {
            steps {
                sh 'bash ./gradlew assemble'
            }
        }
        stage('Test') {
            steps {
                sh 'bash ./gradlew test'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'bash ./gradlew docker'
            }
        }
        stage('Run Docker Image') {
            steps {
                sh 'bash ./gradlew dockerRun'
            }
        }
    }
}
