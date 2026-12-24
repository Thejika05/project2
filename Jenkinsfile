
pipeline {
    agent none

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_USERNAME = 'DOCKERHUB_USERNAME'
        DOCKERHUB_REPOSITORY = 'DOCKERHUB_REPOSITORY'
        DOCKERHUB_CREDENTIAL_ID = 'DOCKERHUB_CREDENTIAL_ID'
        GITHUB_REPOSITORY_URL = 'GITHUB_REPOSITORY_URL'

        IMAGE_NAME = "${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        // BUILD SERVER
        stage('Build and Push Image') {
            agent {
                label 'build-server'
            }

            stages {

                stage('Checkout Source') {
                    steps {
                        git branch: 'main',
                            url: "${GITHUB_REPOSITORY_URL}"
                    }
                }

                stage('Build Docker Image') {
                    steps {
                        sh '''
                            docker build \
                              -t "$IMAGE_NAME:$IMAGE_TAG" \
                              -t "$IMAGE_NAME:latest" .
                        '''
                    }
                }

                stage('Login to Docker Hub') {
                    steps {
                        withCredentials([
                            usernamePassword(
                                credentialsId: "${DOCKERHUB_CREDENTIAL_ID}",
                                usernameVariable: 'DOCKER_USER',
                                passwordVariable: 'DOCKER_PASSWORD'
                            )
                        ]) {
                            sh '''
                                set +x
                                echo "$DOCKER_PASSWORD" | docker login \
                                  --username "$DOCKER_USER" \
                                  --password-stdin
                            '''
                        }
                    }
                }

                stage('Push Docker Image') {
                    steps {
                        sh '''
                            docker push "$IMAGE_NAME:$IMAGE_TAG"
                            docker push "$IMAGE_NAME:latest"
                            docker logout
                        '''
                    }
                }
            }
        }

        // DEPLOYMENT SERVER
        stage('Deploy Application') {
            agent {
                label 'deploy-server'
            }

            steps {
                sh '''
                    set -eu

                    echo "Pulling Docker image..."
                    docker pull "$IMAGE_NAME:$IMAGE_TAG"

                    echo "Stopping previous container..."

                    if docker container inspect company-website \
                       >/dev/null 2>&1; then

                        docker stop company-website
                        docker rm company-website
                    fi

                    echo "Starting new application container..."

                    docker run -d \
                      --name company-website \
                      --restart unless-stopped \
                      -p 9090:80 \
                      "$IMAGE_NAME:$IMAGE_TAG"

                    echo "Verifying application..."

                    attempt=1

                    until curl --fail --silent \
                        http://localhost:9090/ >/dev/null; do

                        if [ "$attempt" -ge 15 ]; then
                            echo "Deployment verification failed."
                            docker logs company-website
                            exit 1
                        fi

                        sleep 2
                        attempt=$((attempt + 1))
                    done

                    echo "Deployment successful!"
                    echo "Application running on port 9090."
                '''
            }
        }
    }

    post {
        success {
            echo 'Company Landing Page pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed. Review the stage logs.'
        }
    }
}
