
// Load the Jenkins Shared Library from the main branch
@Library('SharedlibKKFunda@main') _

// Start Declarative Pipeline
pipeline {

    // Run the pipeline on any available Jenkins agent
    agent any

    // Define pipeline stages
    stages {

        // Stage 1: Send job started notification
        stage('Start Notification') {
            steps {
                // Send STARTED notification to Slack
                sendSlackNotifications('STARTED')
            }
        }

        // Stage 2: Checkout source code from GitHub
        stage('Git Checkout') {
            steps {
                // Print checkout message in Jenkins console
                echo 'Git Checkout Started'

                // Clone the master branch from GitHub
                git branch: 'master',
                    url: 'https://github.com/appleanil/maven-webapplication-project-kkfunda.git'
            }
        }

        // Stage 3: Build the Maven application
        stage('Build') {
            steps {
                // Print build message
                echo 'Building...'

                // Clean previous build files and package the application
                sh 'mvn clean package'
            }
        }

        // Stage 4: Execute unit tests
        stage('Test') {
            steps {
                // Print testing message
                echo 'Testing...'

                // Execute Maven test cases
                sh 'mvn test'
            }
        }

        // Stage 5: Deploy the application
        stage('Deploy') {
            steps {
                // Print deployment message
                echo 'Deploying...'

                // Add your deployment commands here
            }
        }
    }

    // Execute actions after pipeline completion
    post {

        // Run when all stages complete successfully
        success {
            // Send SUCCESS notification to Slack
            sendSlackNotifications('SUCCESS')
        }

        // Run when pipeline fails
        failure {
            // Send FAILURE notification to Slack
            sendSlackNotifications('FAILURE')
        }

        // Run regardless of success or failure
        always {
            // Send ENDED notification to Slack
            sendSlackNotifications('ENDED')
        }
    }
}
