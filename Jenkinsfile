                                                                                                                                                
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'github-training:ci'
        CONTAINER_NAME = 'github-training-ci-test'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/python -m pip install --upgrade pip
                    .venv/bin/python -m pip install -r requirements.txt
                '''
            }
        }

        stage('Unit Test') {
    steps {
        sh '''
            mkdir -p test-results
            .venv/bin/python -m pytest -v \
                --junitxml=test-results/pytest-results.xml
        '''
    }
}

        stage('Docker Build') {
            steps {
                sh 'docker build -t "$IMAGE_NAME" .'
            }
        }

        stage('Container Test') {
            steps {
                sh '''
                    set -eu

                    docker rm -f "$CONTAINER_NAME" 2>/dev/null || true

                    docker run -d \
                        --name "$CONTAINER_NAME" \
                        -p 127.0.0.1:5001:5000 \
                        "$IMAGE_NAME"

                    cleanup() {
                        docker rm -f "$CONTAINER_NAME" >/dev/null 2>&1 || true
                    }
                    trap cleanup EXIT

                    for attempt in $(seq 1 15); do
                        if curl --fail --silent \
                            http://127.0.0.1:5001/health; then
                            echo "Container health test passed"
                            exit 0
                        fi

                        sleep 2
                    done

                    echo "Container health test failed"
                    docker logs "$CONTAINER_NAME"
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: 'test-results/*.xml'
        }
        success {
            echo 'Unit tests and container test passed!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}

