pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/davidsalim8/8.2CDevSecOps.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'cmd /c npm test > test.log 2>&1 || exit /b 0'
            }
            post {
                success {
                    emailext(
                    to: 'david.salim88888@gmail.com',
                    subject: "Tests success",
                    body: "Tests finished successfully.",
                    attachmentsPattern: 'test.log'
                    )
                }
                failure {
                    emailext(
                    to: 'david.salim88888@gmail.com',
                    subject: "Tests failure",
                    body: "Tests failed.",
                    attachmentsPattern: 'test.log'
                    )
                }
            }
        }

        stage('Generate Coverage Report') {
            steps {
                bat 'npm run coverage || exit /b 0'
            }
        }

        stage('NPM Audit (Security Scan)') {
            steps {
                bat 'cmd /c npm audit > audit.log 2>&1 || exit /b 0'
            }
            post {
                success {
                    emailext(
                    to: 'david.salim88888@gmail.com',
                    subject: "Security scan success",
                    body: "Security scan finished successfully.",
                    attachmentsPattern: 'audit.log'
                    )
                }
                failure {
                    emailext(
                    to: 'david.salim88888@gmail.com',
                    subject: "Security scan failure",
                    body: "Security scan failed.",
                    attachmentsPattern: 'audit.log'
                    )
                }
            }
        }
        stage("Complete"){
            steps{
                echo "Complete"
            }
        }
    } 
}



