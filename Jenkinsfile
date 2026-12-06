
pipeline {
    agent any

    stages {

        // Stage 1: Git Checkout
        stage('Git Checkout') {
            steps {
                echo 'Git Checkout Started'

                git branch: 'master',
                    url: 'https://github.com/appleanil/maven-webapplication-project-kkfunda.git'
            }
        }

        // Stage 2: Install Maven
        stage('Install Maven') {
            steps {
                echo 'Installing Maven...'

                sh '''
                    sudo apt update
                    sudo apt install -y maven
                '''

                // Verify Maven installation
                sh 'mvn -version'
            }
        }

        // Stage 3: Build
        stage('Build') {
            steps {
                echo 'Building...'
                sh 'mvn clean package'
            }
        }

        // Stage 4: Test
        stage('Test') {
            steps {
                echo 'Testing...'
                sh 'mvn test'
            }
        }

        // Stage 5: Deploy
        stage('Deploy') {
            steps {
                echo 'Deploying...'
            }
        }
    }
}
