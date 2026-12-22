pipeline {
    agent any

    stages {

        stage('Test SSH Connection') {
            steps {
                echo 'Testing SSH Connection...'

                sshagent(credentials: ['AWS']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ubuntu@13.60.163.92 "echo SSH Connection Successful"
                    '''
                }
            }
        }

        stage('Pipeline Completed') {
            steps {
                echo 'Pipeline executed successfully!'
            }
        }
    }
}