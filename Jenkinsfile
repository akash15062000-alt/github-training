
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'github-training'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log -1 --oneline'
            }
        }

        stage('Install Dependencies and Test') {
            steps {
                sh '''
                    set -eu
                    python3 -m venv .venv
                    .venv/bin/python -m pip install --upgrade pip
                    .venv/bin/pip install -r requirements.txt
                    .venv/bin/python -m pytest -v
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    set -eu
                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    set -eu

                    CONTAINER_NAME="training-smoke-${BUILD_NUMBER}"

                    cleanup() {
                        docker rm -f "$CONTAINER_NAME" >/dev/null 2>&1 || true
                    }
                    trap cleanup EXIT

                    docker run -d \
                      --name "$CONTAINER_NAME" \
                      -p 127.0.0.1::5000 \
                      "${IMAGE_NAME}:${BUILD_NUMBER}"

                    PORT=""
                    for i in $(seq 1 20); do
                        PORT=$(docker port "$CONTAINER_NAME" 5000/tcp \
                          | sed 's/.*://') || true

                        if [ -n "$PORT" ] && \
                           curl -fsS "http://127.0.0.1:$PORT/health"; then
                            echo "Smoke test passed"
                            exit 0
                        fi

                        sleep 2
                    done

                    docker logs "$CONTAINER_NAME"
                    echo "Smoke test failed"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'CI pipeline passed.'
        }
        failure {
            echo 'CI pipeline failed. Check the failed stage and logs.'
        }
    }
}
