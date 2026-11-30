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
        BACKEND_IMAGE  = 'mini-shop-backend'
        CATALOG_IMAGE  = 'mini-shop-catalog'
        FRONTEND_IMAGE = 'mini-shop-frontend'

        ENABLE_RELEASE_PIPELINE = 'false'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.GIT_SHA = sh(
                        script: 'git rev-parse HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG = "${BUILD_NUMBER}-${env.GIT_SHA.take(12)}"

                    if (env.CHANGE_ID) {
                        env.CI_COMPOSE_PROJECT = "mini-shop-pr-${BUILD_NUMBER}"
                    }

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
                    docker compose version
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

                // TODO: Add frontend linting when an npm lint script exists.
            }
        }

        stage('Unit Tests and Coverage') {
            parallel {

                stage('Backend Tests') {
                    steps {
                        dir('src/backend') {
                            sh '''
                                set -eu
                                mkdir -p reports

                                .venv/bin/python -m pytest -v \
                                    --cov=app \
                                    --cov-report=term-missing \
                                    --cov-report=xml:reports/backend-coverage.xml \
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
                                    --cov=app \
                                    --cov-report=term-missing \
                                    --cov-report=xml:reports/catalog-coverage.xml \
                                    --junitxml=reports/catalog-results.xml
                            '''
                        }
                    }
                }

                stage('Frontend Tests') {
                    steps {
                        dir('src/frontend') {
                            sh 'mkdir -p reports'

                            withEnv([
                                'JEST_JUNIT_OUTPUT_DIR=reports',
                                'JEST_JUNIT_OUTPUT_NAME=frontend-results.xml'
                            ]) {
                                sh '''
                                    set -eu

                                    npm test -- --ci \
                                        --coverage \
                                        --coverageReporters=text \
                                        --coverageReporters=lcov \
                                        --reporters=default \
                                        --reporters=jest-junit
                                '''
                            }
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

                    echo "All three Docker images exist."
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

                                docker compose \
                                    -p "$CI_COMPOSE_PROJECT" \
                                    up -d \
                                    --wait \
                                    --wait-timeout 120 \
                                    --pull never

                                docker compose \
                                    -p "$CI_COMPOSE_PROJECT" \
                                    exec -T frontend \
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

                                                console.log(
                                                    `Integration test passed: ${products.length} products`
                                                );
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
            }
        }

        stage('Authenticate to AWS ECR') {
            when {
                allOf {
                    branch 'main'
                    expression {
                        env.ENABLE_RELEASE_PIPELINE == 'true'
                    }
                }
            }

            steps {
                withCredentials([
                    string(
                      credentialsId: 'aws-access-key-id',
                      variable: 'AWS_ACCESS_KEY_ID'
                    ),
                    string(
                      credentialsId: 'aws-secret-access-key',
                      variable: 'AWS_SECRET_ACCESS_KEY'
                    ),
                ]) {
                    sh '''
                        set -eu

                        export AWS_DEFAULT_REGION=eu-west-3

                        aws sts get-caller-identity

                        aws ecr get-login-password \
                            --region "$AWS_DEFAULT_REGION" \
                        | docker login \
                            --username AWS \
                            --password-stdin \
                            590184020603.dkr.ecr.eu-west-3.amazonaws.com
                    '''
                }
            }

        }
        stage('Tag Docker images') {
            when {
                allOf {
                    branch 'main'
                    expression {
                        env.ENABLE_RELEASE_PIPELINE == 'true'
                    }
                }
            }

            steps {
               sh '''
                    set -eu

                    docker tag ${BACKEND_IMAGE}:${IMAGE_TAG} 590184020603.dkr.ecr.eu-west-3.amazonaws.com/${BACKEND_IMAGE}:${IMAGE_TAG}
                    docker tag ${CATALOG_IMAGE}:${IMAGE_TAG} 590184020603.dkr.ecr.eu-west-3.amazonaws.com/${CATALOG_IMAGE}:${IMAGE_TAG}
                    docker tag ${FRONTEND_IMAGE}:${IMAGE_TAG} 590184020603.dkr.ecr.eu-west-3.amazonaws.com/${FRONTEND_IMAGE}:${IMAGE_TAG}
                '''
            }
        }

        stage('Publish Images to ECR') {
            when {
                allOf {
                    branch 'main'
                    expression {
                        env.ENABLE_RELEASE_PIPELINE == 'true'
                    }
                }
            }

            steps {
                 sh '''
                    set -eu

                    docker push 590184020603.dkr.ecr.eu-west-3.amazonaws.com/${BACKEND_IMAGE}:${IMAGE_TAG}
                    docker push 590184020603.dkr.ecr.eu-west-3.amazonaws.com/${CATALOG_IMAGE}:${IMAGE_TAG}
                    docker push 590184020603.dkr.ecr.eu-west-3.amazonaws.com/${FRONTEND_IMAGE}:${IMAGE_TAG}
                '''
                
            }
        }


        stage('Verify Published Images') {
            when {
                allOf {
                    branch 'main'
                    expression {
                        env.ENABLE_RELEASE_PIPELINE == 'true'
                    }
                }
            }

            steps {
                echo 'TODO: Verify the three images in ECR.'
                error('ECR image verification is not implemented yet.')
            }
        }


        stage('Capture Image Digests') {
            when {
                allOf {
                    branch 'main'
                    expression {
                        env.ENABLE_RELEASE_PIPELINE == 'true'
                    }
                }
            }

            steps {
                echo 'TODO: Capture and save the ECR image digests.'
                error('Image digest capture is not implemented yet.')
            }
        }


        stage('Deploy to Staging') {
            when {
                allOf {
                    branch 'main'
                    expression {
                        env.ENABLE_RELEASE_PIPELINE == 'true'
                    }
                }
            }

            steps {
                echo 'TODO: Deploy the verified image digests to the staging environment.'
                error('Staging deployment is not implemented yet.')
            }
        }

        stage('Staging Smoke Tests') {
            when {
                allOf {
                    branch 'main'
                    expression {
                        env.ENABLE_RELEASE_PIPELINE == 'true'
                    }
                }
            }

            steps {
                echo 'TODO: Run smoke tests against staging.'
                error('Staging smoke tests are not implemented yet.')
            }
        }


        stage('Production Approval') {
            when {
                allOf {
                    branch 'main'
                    expression {
                        env.ENABLE_RELEASE_PIPELINE == 'true'
                    }
                }
            }

            steps {
                input(
                    message: "Staging checks passed. Deploy ${IMAGE_TAG} to production?",
                    ok: 'Approve production deployment'
                )
            }
        }


        stage('Deploy to Production') {
            when {
                allOf {
                    branch 'main'
                    expression {
                        env.ENABLE_RELEASE_PIPELINE == 'true'
                    }
                }
            }

            steps {
                echo 'TODO: Deploy the same image digests to production.'
                error('Production deployment is not implemented yet.')
            }
        }


        stage('Production Verification') {
            when {
                allOf {
                    branch 'main'
                    expression {
                        env.ENABLE_RELEASE_PIPELINE == 'true'
                    }
                }
            }

            steps {
                echo 'TODO: Verify production health and application functionality.'
                error('Production verification is not implemented yet.')
            }
        }
    }



    post {
        always {

            junit(
                allowEmptyResults: true,
                testResults: '''
                    src/backend/reports/backend-results.xml,
                    src/catalog/reports/catalog-results.xml,
                    src/frontend/reports/frontend-results.xml
                '''
            )

            archiveArtifacts(
                artifacts: '''
                    src/backend/reports/**,
                    src/catalog/reports/**,
                    src/frontend/reports/**,
                    src/frontend/coverage/lcov.info
                ''',
                allowEmptyArchive: true
            )

            script {
                if (env.CI_COMPOSE_PROJECT?.trim()) {
                    dir('src') {
                        sh '''
                            docker compose \
                                -p "$CI_COMPOSE_PROJECT" \
                                down --volumes --remove-orphans || true
                        '''
                    }
                }

                if (env.CHANGE_ID?.trim()) {
                    sh '''
                        docker image rm \
                            ${BACKEND_IMAGE}:${IMAGE_TAG} \
                            ${CATALOG_IMAGE}:${IMAGE_TAG} \
                            ${FRONTEND_IMAGE}:${IMAGE_TAG} \
                            || true
                    '''
                }
            }

            echo "Build ${BUILD_NUMBER} finished: ${currentBuild.currentResult}"
            echo "Job: ${JOB_NAME}"
            echo "Build URL: ${BUILD_URL}"
        }

        success {
            script {
                if (env.BRANCH_NAME == 'main') {
                    echo 'Main branch CI passed. Release and deployment stages remain disabled.'
                } else if (env.CHANGE_ID) {
                    echo 'Pull request validation passed.'
                } else {
                    echo 'Feature branch CI passed.'
                }
            }
        }

        failure {
            echo 'Pipeline failed. Review the failed stage and test reports.'
        }
    }
}