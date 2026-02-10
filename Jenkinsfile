pipeline {
    agent any

    tools {
        maven 'Maven 3.9'
        jdk 'JDK 17'
    }

   stage('Build') {
    steps {
        echo 'Building application...'
        bat 'npm --version'
        bat 'npm install'
    }
}

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
 test-ci

                echo 'Building application...'
  main
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
 test-ci

                echo 'Running Unit Tests...'
 main
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
 test-ci

                echo 'Packaging application...'
 main
                bat 'mvn package'
            }
        }
    }
}
