pipeline {
    agent any

    stages {

        stage('Test SSH Connection') {
            steps {
                echo 'Testing SSH Connection...'

                sshagent(credentials: ['ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ubuntu@YOUR_SERVER_IP "echo SSH Connection Successful"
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