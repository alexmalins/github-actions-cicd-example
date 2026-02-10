pipeline {
    agent any

    tools {

        maven 'Maven 3.9'
        jdk 'JDK 17'
    }

    stages {

        maven 'Maven 3.9'     // Must match Jenkins Global Tool name
        jdk 'JDK 17'          // Must match Jenkins Global Tool name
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
                echo 'Building application...'

                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {

                echo 'Running Unit Tests...'

                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {

                echo 'Packaging application...'

                bat 'mvn package'
            }
        }
    }
}
    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}

