```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = "my-html-website"
        IMAGE_TAG = "3"
        DEPLOY_SERVER = "ubuntu@16.192.62.139"
        CONTAINER_NAME = "my-html-website"
    }

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Downloading source code from GitHub...'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'

                sh '''
                    set -e
                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                    docker images
                '''
            }
        }

        stage('Transfer Image and Deploy') {
            steps {
                sshagent(['AWS']) {

                    sh '''
                        set -e

                        echo "Transferring Docker image to deployment EC2..."

                        docker save ${IMAGE_NAME}:${IMAGE_TAG} | gzip | \
                        ssh -o BatchMode=yes \
                            ubuntu@16.192.62.139 \
                            "gunzip | docker load"

                        echo "Deploying application..."

                        ssh -o BatchMode=yes ubuntu@16.192.62.139 '
                            docker rm -f my-html-website || true

                            docker run -d \
                                --name my-html-website \
                                --restart unless-stopped \
                                -p 80:80 \
                                my-html-website:3

                            docker ps
                        '

                        echo "Deployment completed successfully!"
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking website availability...'

                sh '''
                    set -e

                    sleep 5

                    curl -f http://16.192.62.139
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Website deployed successfully!'
            echo 'Website URL: http://16.192.62.139'
        }

        failure {
            echo 'FAILED: Check Jenkins Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
```