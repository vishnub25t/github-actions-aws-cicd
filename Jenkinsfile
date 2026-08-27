pipeline {
    agent none

    environment {
        DOCKER_IMAGE = "${DOCKERHUB_USERNAME}/vishnu-lab"
    }

    stages {

        stage('Checkout') {
            agent { label 'dev' }

            steps {
                checkout scm
            }
        }

        stage('SonarQube Scan') {
            agent { label 'dev' }

            steps {
                withSonarQubeEnv('SonarQube') {
                    withCredentials([
                        string(
                            credentialsId: 'SONAR_TOKEN',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        sh '''
                            sonar-scanner \
                              -Dsonar.projectKey=app.js \
                              -Dsonar.sources=. \
                              -Dsonar.qualitygate.wait=true
                        '''
                    }
                }
            }
        }

        stage('Build') {
            agent { label 'dev' }

            steps {
                sh '''
                    npm install
                    npm run build
                '''
            }
        }

        stage('Test') {
            agent { label 'dev' }

            steps {
                sh '''
                    npm install
                    npm test
                '''
            }
        }

        stage('Docker Login') {
            agent { label 'dev' }

            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login \
                            -u "$DOCKER_USERNAME" \
                            --password-stdin
                    '''
                }
            }
        }

        stage('Docker Build & Push') {
            agent { label 'dev' }

            steps {
                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short=7 HEAD',
                        returnStdout: true
                    ).trim()

                    sh '''
                        docker build \
                            -f Dockerfile \
                            -t dockerfile-image .

                        docker tag dockerfile-image \
                            ${DOCKER_IMAGE}:${IMAGE_TAG}

                        docker push \
                            ${DOCKER_IMAGE}:${IMAGE_TAG}
                    '''
                }
            }
        }

        stage('Deploy to Dev Server') {
            agent { label 'dev' }

            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ec2-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'EC2_USER'
                    ),
                    string(
                        credentialsId: 'EC2_HOST',
                        variable: 'EC2_HOST'
                    )
                ]) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no \
                            -i "$SSH_KEY" \
                            "$EC2_USER@$EC2_HOST" "
                            
                            docker pull ${DOCKER_IMAGE}:${IMAGE_TAG}

                            docker stop my-app || true
                            docker rm my-app || true

                            docker run -d \
                                --name my-app \
                                -p 80:3000 \
                                --restart unless-stopped \
                                ${DOCKER_IMAGE}:${IMAGE_TAG}
                        "
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }

        always {
            echo "Build: ${env.BUILD_NUMBER}"
            echo "Commit: ${env.GIT_COMMIT}"
        }
    }
}
