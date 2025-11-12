pipeline {
    agent any

    environment {
        IMAGE_NAME = "nodejs-todo-app"
        CONTAINER_NAME = "nodejs-todo-container"
        PORT = "3000"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/yourusername/nodejs-todo-pipeline'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image ${IMAGE_NAME}"
                bat "docker build -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Run Docker Container') {
            steps {
                echo "Running Docker container ${CONTAINER_NAME}"
                bat """
                docker stop ${CONTAINER_NAME} || echo No container
                docker rm ${CONTAINER_NAME} || echo No container
                docker run -d -p ${PORT}:${PORT} --name ${CONTAINER_NAME} ${IMAGE_NAME}:latest
                """
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline completed successfully!"
        }
        failure {
            echo "❌ Pipeline failed!"
        }
    }
}
