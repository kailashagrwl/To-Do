pipeline {
    agent {
        label 'built-in'
    }

    environment {
        IMAGE_NAME = "frontend-app"
        CONTAINER_NAME = "frontend-container"
        EC2_IP = "3.84.243.158"
    }

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/kailashagrwl/To-Do'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Run Health Validation') {
            steps {
                sh '''
                docker stop test-container || true
                docker rm test-container || true

                docker run -d -p 8081:80 --name test-container $IMAGE_NAME

                sleep 10

                curl -f http://localhost:8081/health

                docker stop test-container
                docker rm test-container
                '''
            }
        }

        stage('Deploy to AWS EC2') {
            steps {
                sshagent(['ec2-ssh-key']) {
                    sh """
                    scp -o StrictHostKeyChecking=no Dockerfile nginx.conf index.html style.css script.js ubuntu@$EC2_IP:/home/ubuntu/

                    ssh -o StrictHostKeyChecking=no ubuntu@$EC2_IP '
                        docker stop $CONTAINER_NAME || true
                        docker rm $CONTAINER_NAME || true
                        docker rmi $IMAGE_NAME || true

                        docker build -t $IMAGE_NAME /home/ubuntu

                        docker run -d \
                        --name $CONTAINER_NAME \
                        -p 80:80 \
                        $IMAGE_NAME
                    '
                    """
                }
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful!'
        }

        failure {
            echo 'Deployment Failed!'
        }
    }
}