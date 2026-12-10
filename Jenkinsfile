stage('Test SSH Connection') {
    steps {
        sshagent(['AWS']) {
            sh '''
                ssh -o BatchMode=yes \
                    -o StrictHostKeyChecking=yes \
                    ubuntu@16.192.62.139 \
                    "echo SSH SUCCESS"
            '''
        }
    }
}