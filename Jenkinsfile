```groovy
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Bank Application source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Bank Application using Maven'
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'
                sh 'mvn test'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'target/*', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Bank Application pipeline completed successfully!'
        }

        failure {
            echo 'Bank Application pipeline failed. Check the console output.'
        }
    }
}
```
