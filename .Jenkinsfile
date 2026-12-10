```groovy
pipeline {
    agent any

    stages {
        stage('Test SSH Connection') {
            steps {
                sshagent(['AWS']) {
                    sh '''
                        echo "Testing SSH connection..."

                        ssh -o BatchMode=yes \
                            -o StrictHostKeyChecking=yes \
                            ubuntu@16.192.62.139 \
                            "echo SSH SUCCESS"
                    '''
                }
            }
        }
    }
}
```