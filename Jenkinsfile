// SIT753 6.1C - Part 1 Task 1
// Mock pipeline with 7 stages. Each stage only prints the task and the tool.
pipeline {
    agent any

    // Check GitHub for new commits every minute (no webhook needed)
    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Task: Compile and package the code'
                echo 'Tool: Maven'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Task: Run unit tests to check the code works as expected'
                echo 'Task: Run integration tests to check the components work together'
                echo 'Tools: JUnit (unit tests), Selenium (integration tests)'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Task: Analyse the code to make sure it meets industry standards'
                echo 'Tool: SonarQube'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Task: Scan the code to find security vulnerabilities'
                echo 'Tool: OWASP Dependency-Check'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Task: Deploy the application to a staging server'
                echo 'Tool: AWS CLI (deploy to AWS EC2 staging instance)'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Task: Run integration tests on the staging environment'
                echo 'Tool: Selenium'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Task: Deploy the application to the production server'
                echo 'Tool: AWS CLI (deploy to AWS EC2 production instance)'
            }
        }
    }
}
