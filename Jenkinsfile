pipeline {
    agent any

    environment {
        IMAGE_NAME     = "my-html-website"
        CONTAINER_NAME = "my-html-container"
        DEPLOY_HOST    = "13.60.163.92"
        DEPLOY_USER    = "ubuntu"
        APP_PORT       = "8081"
    }

    stages {

        // 1. Checkout source code from GitHub
        stage('Checkout Code') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        // 2. Build Docker image
        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'

                sh '''
                    set -e

                    docker build \
                        -t ${IMAGE_NAME}:${BUILD_NUMBER} .

                    docker tag \
                        ${IMAGE_NAME}:${BUILD_NUMBER} \
                        ${IMAGE_NAME}:latest
                '''
            }
        }

        // 3. Transfer Docker image to deployment EC2
        stage('Transfer Docker Image') {
            steps {
                echo 'Transferring Docker image to deployment server...'

                sshagent(credentials: ['AWS']) {
                    sh '''
                        set -euo pipefail

                        docker save ${IMAGE_NAME}:${BUILD_NUMBER} | gzip -c | \
                        ssh -o StrictHostKeyChecking=no \
                            ${DEPLOY_USER}@${DEPLOY_HOST} \
                            'gunzip -c | docker load'
                    '''
                }
            }
        }

        // 4. Deploy container on deployment EC2
        stage('Deploy Application') {
            steps {
                echo 'Deploying application...'

                sshagent(credentials: ['AWS']) {
                    sh '''
                        set -e

                        ssh -o StrictHostKeyChecking=no \
                            ${DEPLOY_USER}@${DEPLOY_HOST} \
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

        // 5. Verify deployment
        stage('Verify Deployment') {
            steps {
                echo 'Verifying deployed application...'

                sshagent(credentials: ['AWS']) {
                    sh '''
                        set -e

                        echo "Checking remote Docker container..."

                        ssh -o StrictHostKeyChecking=no \
                            ${DEPLOY_USER}@${DEPLOY_HOST} \
                            "docker ps --filter name=${CONTAINER_NAME}"

                        echo "Testing website..."

                        curl --fail --show-error \
                            --retry 10 \
                            --retry-delay 3 \
                            --retry-connrefused \
                            http://${DEPLOY_HOST}:${APP_PORT}/

                        echo "Website is responding successfully!"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Website deployed successfully!'
            echo 'Website URL: http://13.60.163.92:8081'
        }

        failure {
            echo 'FAILED: Check Jenkins Console Output for the failed stage.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}