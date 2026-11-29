
pipeline {
    agent {
        label 'docker-python-node'
    }

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(
            numToKeepStr: '5',
            artifactNumToKeepStr: '10'
        ))
        skipDefaultCheckout(true)
    }

    environment {
        BACKEND_IMAGE = "mini-shop-backend"
        CATALOG_IMAGE = "mini-shop-catalog"
        FRONTEND_IMAGE = "mini-shop-frontend"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.GIT_SHA = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG = "${BUILD_NUMBER}-${env.GIT_SHA}"

                    echo "Branch: ${env.BRANCH_NAME ?: 'unknown'}"
                    echo "PR ID: ${env.CHANGE_ID ?: 'not a PR'}"
                    echo "PR source: ${env.CHANGE_BRANCH ?: 'N/A'}"
                    echo "PR target: ${env.CHANGE_TARGET ?: 'N/A'}"
                    echo "Commit: ${env.GIT_SHA}"
                    echo "Image tag: ${env.IMAGE_TAG}"
                }
            }
        }

        stage('Verify Build Environment') {
            steps {
                sh '''
                    set -eu

                    python3 --version
                    node --version
                    npm --version
                    docker version
                    git --version
                '''
            }
        }


        stage('Install Dependencies') {
            parallel {

                stage('Backend Dependencies') {
                    steps {
                        dir('src/backend') {
                            sh '''
                                set -eu
                                python3 -m venv .venv
                                .venv/bin/pip install --upgrade pip
                                .venv/bin/pip install -r requirements-dev.txt
                            '''
                        }
                    }
                }

                stage('Catalog Dependencies') {
                    steps {
                        dir('src/catalog') {
                            sh '''
                                set -eu
                                python3 -m venv .venv
                                .venv/bin/pip install --upgrade pip
                                .venv/bin/pip install -r requirements-dev.txt
                            '''
                        }
                    }
                }

                stage('Frontend Dependencies') {
                    steps {
                        dir('src/frontend') {
                            sh 'npm ci'
                        }
                    }
                }
            }
        }


        stage('Code Quality') {
            parallel {

                stage('Backend Quality') {
                    steps {
                        dir('src/backend') {
                            sh '''
                                set -eu
                                .venv/bin/black --check ./app ./tests
                                .venv/bin/isort --check-only ./app ./tests
                                .venv/bin/flake8 ./app ./tests
                            '''
                        }
                    }
                }

                stage('Catalog Quality') {
                    steps {
                        dir('src/catalog') {
                            sh '''
                                set -eu
                                .venv/bin/black --check ./app ./tests
                                .venv/bin/isort --check-only ./app ./tests
                                .venv/bin/flake8 ./app ./tests
                            '''
                        }
                    }
                }

                // TODO:
                // Add frontend linting once an npm lint script exists.
            }
        }

        stage('Unit Tests') {
            parallel {

                stage('Backend Tests') {
                    steps {
                        dir('src/backend') {
                            sh '''
                                set -eu
                                mkdir -p reports
                                .venv/bin/python -m pytest -v \
                                    --junitxml=reports/backend-results.xml
                            '''
                        }
                    }
                }

                stage('Catalog Tests') {
                    steps {
                        dir('src/catalog') {
                            sh '''
                                set -eu
                                mkdir -p reports
                                .venv/bin/python -m pytest -v \
                                    --junitxml=reports/catalog-results.xml
                            '''
                        }
                    }
                }

                stage('Frontend Tests') {
                    steps {
                        dir('src/frontend') {
                            sh '''
                                set -eu
                                npm test -- --ci \
                                    --reporters=default \
                                    --reporters=jest-junit
                            '''
                        }
                    }
                }
            }
        }

        stage('Build Docker Images') {
            when {
                anyOf {
                    changeRequest()
                    branch 'main'
                }
            }

            parallel {

                stage('Backend Image') {
                    steps {
                        sh '''
                            set -eu
                            docker build \
                                -t ${BACKEND_IMAGE}:${IMAGE_TAG} \
                                -f src/backend/Dockerfile src/backend
                        '''
                    }
                }

                stage('Catalog Image') {
                    steps {
                        sh '''
                            set -eu
                            docker build \
                                -t ${CATALOG_IMAGE}:${IMAGE_TAG} \
                                -f src/catalog/Dockerfile src/catalog
                        '''
                    }
                }

                stage('Frontend Image') {
                    steps {
                        sh '''
                            set -eu
                            docker build \
                                -t ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                                -f src/frontend/Dockerfile src/frontend
                        '''
                    }
                }
            }
        }

        stage('Verify Docker Images') {
            when {
                anyOf {
                    changeRequest()
                    branch 'main'
                }
            }

            steps {
                sh '''
                    set -eu

                    docker image inspect ${BACKEND_IMAGE}:${IMAGE_TAG}
                    docker image inspect ${CATALOG_IMAGE}:${IMAGE_TAG}
                    docker image inspect ${FRONTEND_IMAGE}:${IMAGE_TAG}

                    echo "All images exist."
                '''
            }
        }

        stage('PR Validation') {
            when {
                changeRequest()
            }

            stages {

                stage('PR Context') {
                    steps {
                        echo "Validating Pull Request ${CHANGE_ID}"
                        echo "Source: ${CHANGE_BRANCH}"
                        echo "Target: ${CHANGE_TARGET}"
                    }
                }

                stage('Container Integration Tests') {
                    steps {
                        dir('src') {
                            sh '''
                                set -eu

                                PROJECT="mini-shop-pr-${BUILD_NUMBER}"

                                docker compose -p "$PROJECT" up \
                                    -d --build --wait --wait-timeout 120

                                docker compose -p "$PROJECT" exec -T frontend \
                                    node -e '
                                    fetch("http://localhost:3000/api/products")
                                        .then(async response => {
                                        if (!response.ok) {
                                            throw new Error(`HTTP ${response.status}`);
                                        }

                                        const products = await response.json();

                                        if (!Array.isArray(products) || products.length === 0) {
                                            throw new Error("No products returned");
                                        }

                                        console.log(`Integration test passed: ${products.length} products`);
                                        })
                                        .catch(error => {
                                        console.error(error);
                                        process.exit(1);
                                        });
                                    '
                            '''
                        }
                    }
}

                stage('Dependency and Security Scans') {
                    steps {
                        echo '''
                        TODO:
                        1. Run pip-audit for Python dependencies.
                        2. Run npm audit for frontend dependencies.
                        3. Add secret scanning.
                        4. Add Trivy image vulnerability scanning.
                        '''
                    }
                }
            }
        }
    }


    post {
        always {

            junit(
                allowEmptyResults: true,
                testResults: 'src/backend/reports/*.xml,src/catalog/reports/*.xml,src/frontend/junit.xml'
            )

            echo "Build ${BUILD_NUMBER} finished: ${currentBuild.currentResult}"
            echo "Job: ${JOB_NAME}"
            echo "Build URL: ${BUILD_URL}"
        }

        success {
            echo "CI pipeline passed successfully."
        }

        failure {
            echo "CI pipeline failed. Review the failed stage and test reports."
        }

        // TODO:
        // Add Docker cleanup after integration testing is implemented.
    }
}
