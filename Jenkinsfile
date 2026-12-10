pipeline {
    agent any

    environment {
        IMAGE_NAME = "my-html-website"
        CONTAINER_NAME = "my-html-container"
        DEPLOY_HOST = "16.192.62.139"
        DEPLOY_USER = "ubuntu"
        APP_PORT = "8081"
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    set -e
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Transfer Image and Deploy') {
            steps {
                sshagent(credentials: ['AWS']) {
                    sh '''
                        set -euo pipefail

                        echo "Transferring image to deployment EC2"

                        docker save ${IMAGE_NAME}:${BUILD_NUMBER} | gzip | \
                        ssh -o BatchMode=yes ${DEPLOY_USER}@${DEPLOY_HOST} \
                        'gunzip | docker load'

                        echo "Replacing old container and starting new one"

                        ssh -o BatchMode=yes ${DEPLOY_USER}@${DEPLOY_HOST} \
                        "docker rm -f ${CONTAINER_NAME} >/dev/null 2>&1 || true; \
                         docker run -d \
                           --name ${CONTAINER_NAME} \
                           --restart unless-stopped \
                           -p ${APP_PORT}:80 \
                           ${IMAGE_NAME}:${BUILD_NUMBER}"
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sshagent(credentials: ['AWS']) {
                    sh '''
                        set -e
                        ssh -o BatchMode=yes ${DEPLOY_USER}@${DEPLOY_HOST} \
                          "docker ps --filter name=${CONTAINER_NAME}"

                        curl --fail --show-error --retry 5 --retry-delay 2 \
                          http://${DEPLOY_HOST}:${APP_PORT}/
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Website deployed to the second EC2 server.'
        }
        failure {
            echo 'FAILED: Check the Jenkins Console Output.'
        }
    }
}

