pipeline {
    agent any

    environment {
        SONAR_HOME = tool "Sonar"
    }

    stages {

        stage("Clone Code from GitHub") {
            steps {
                git url: "https://github.com/SambhavSinghChouhan-CN/Devsecops.git", branch: "main"
            }
        }

        
        stage("Run Tests & Generate Coverage") {
    steps {
        sh '''
          docker run --rm \
            -v $(pwd)/backend:/app \
            -w /app \
            node:18 \
            sh -c "npm install && npm test -- --coverage || true"
        '''
    }
}

        
        stage("SonarQube Quality Analysis") {
            steps {
                withSonarQubeEnv("Sonar") {
                    sh """
                        ${SONAR_HOME}/bin/sonar-scanner \
                        -Dsonar.projectName=wanderlust \
                        -Dsonar.projectKey=wanderlust \
                        -Dsonar.sources=. \
                        -Dsonar.javascript.lcov.reportPaths=backend/coverage/lcov.info
                    """
                }
            }
        }

        stage("Sonar Quality Gate") {
            steps {
                timeout(time: 2, unit: "MINUTES") {
                    waitForQualityGate abortPipeline: false
                }
            }
        }

        
        stage("OWASP Dependency Check") {
            steps {
                dependencyCheck additionalArguments: '--scan ./', odcInstallation: 'dc'
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }

        
        stage("Trivy File System Scan") {
            steps {
                sh '''
                  trivy fs . --format table -o trivy-fs-report.html || true
                '''
            }
        }

        
        stage("Deploy using Docker Compose") {
            steps {
                sh '''
                  docker-compose down || true
                  docker-compose build --no-cache
                  docker-compose up -d
                '''
            }
        }

        
        stage("DAST - OWASP ZAP Scan") {
            steps {
                sh '''
                  docker run --rm \
                    --user root \
                    -v $(pwd):/zap/wrk \
                    ghcr.io/zaproxy/zaproxy:stable \
                    zap-baseline.py \
                    -t http://3.80.137.105:8080 \
                    -r zap-dast-report.html \
                    -m 3 || true
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '*.html', allowEmptyArchive: true
        }
    }
}