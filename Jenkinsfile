pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        DOCKER_BIN = "C:\\Users\\User\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin"
        PATH = "${DOCKER_BIN};${PATH}"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat 'C:\\Users\\User\\AppData\\Local\\Python\\bin\\python.exe app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat """
                    @echo off
                    "${DOCKER_BIN}\\docker.exe" build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} .
                """
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat """
                    @echo off
                    "${DOCKER_BIN}\\docker.exe" push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}
                """
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }
    }
}
