pipeline {
    agent any

    environment {
        IMAGE_NAME = "my-html-website"
        CONTAINER_NAME = "my-html-container"
        DEPLOY_HOST = "13.60.163.92"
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
                sshagent(credentials: ['deploy-server-key']) {
                    sh '''#!/bin/bash
                        set -euo pipefail

                        echo "Transferring Docker image..."

                        docker save ${IMAGE_NAME}:${BUILD_NUMBER} | gzip | \
                        ssh -o StrictHostKeyChecking=no \
                        ${DEPLOY_USER}@${DEPLOY_HOST} \
                        'gunzip | docker load'

                        echo "Deploying container..."

                        ssh ${DEPLOY_USER}@${DEPLOY_HOST} \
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
                sshagent(credentials: ['deploy-server-key']) {
                    sh '''#!/bin/bash
                        set -e

                        ssh ${DEPLOY_USER}@${DEPLOY_HOST} \
                        "docker ps --filter name=${CONTAINER_NAME}"

                        curl --fail --show-error \
                        --retry 5 --retry-delay 2 \
                        http://${DEPLOY_HOST}:${APP_PORT}/
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Website deployed!'
        }
        failure {
            echo 'FAILED: Check Jenkins Console Output.'
        }
    }
}