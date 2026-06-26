pipeline {
    agent any

    environment {
        AWS_REGION    = "ap-south-1"
        IMAGE_TAG     = "${BUILD_NUMBER}"
        SONAR_PROJECT = "salary21"
        SONAR_URL     = "http://13.200.207.170:9000"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-token',
                    url: 'https://github.com/Snaatak-Saarthi/salary21.git'
            }
        }

        stage('Unit Testing') {
            steps {
                dir('salary-api') {
                    sh 'mvn clean test -Dtest="!SalaryApplicationTests" -DfailIfNoTests=false'
                }
            }
            post {
                always { junit 'salary-api/target/surefire-reports/*.xml' }
            }
        }

        stage('SAST & Bugs Analysis') {
            steps {
                dir('salary-api') {
                    withSonarQubeEnv('SonarQube') {
                        sh "mvn sonar:sonar -Dsonar.projectKey=${SONAR_PROJECT} -Dsonar.host.url=${SONAR_URL} -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml"
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('License Scanning') {
            steps {
                dir('salary-api') {
                    sh 'mvn org.codehaus.mojo:license-maven-plugin:2.0.0:add-third-party || true'
                }
            }
            post {
                always {
                    archiveArtifacts artifacts: 'salary-api/target/generated-sources/license/THIRD-PARTY.txt',
                        allowEmptyArchive: true
                }
            }
        }

        stage('Credential Scan') {
            steps {
                sh '''
                    docker run --rm \
                        -v /var/lib/docker/volumes/jenkins_home/_data/workspace/salary-api-pipeline:/scan:ro \
                        zricethezav/gitleaks:latest detect --source /scan --no-git --exit-code 0 \
                        > gitleaks-report.txt 2>&1 || true
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'gitleaks-report.txt', allowEmptyArchive: true
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('salary-api') {
                    sh "docker build -t salary-api:${IMAGE_TAG} ."
                }
            }
        }

        stage('Dependency Scanning') {
            steps {
                sh """
                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        -v /tmp/trivy-cache:/root/.cache/trivy \
                        aquasec/trivy:latest image \
                        --scanners vuln \
                        --format template \
                        --template "@contrib/html.tpl" \
                        --no-progress \
                        salary-api:${IMAGE_TAG} > trivy-report.html 2>/dev/null || true
                """
            }
            post {
                always {
                    publishHTML([allowMissing: true, alwaysLinkToLastBuild: true, keepAll: true,
                        reportDir: '.', reportFiles: 'trivy-report.html', reportName: 'Dependency Scan Report'])
                }
            }
        }

        stage('Push to ECR') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'aws-creds',
                    usernameVariable: 'AWS_ACCESS_KEY_ID', passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                    script {
                        env.AWS_ACCOUNT = sh(script: 'aws sts get-caller-identity --query Account --output text', returnStdout: true).trim()
                        env.ECR_REPO    = "${env.AWS_ACCOUNT}.dkr.ecr.${AWS_REGION}.amazonaws.com/salary-api"
                        sh """
                            aws ecr get-login-password --region ${AWS_REGION} | \
                                docker login --username AWS --password-stdin ${env.AWS_ACCOUNT}.dkr.ecr.${AWS_REGION}.amazonaws.com
                            docker tag salary-api:${IMAGE_TAG} ${env.ECR_REPO}:${IMAGE_TAG}
                            docker tag salary-api:${IMAGE_TAG} ${env.ECR_REPO}:latest
                            docker push ${env.ECR_REPO}:${IMAGE_TAG}
                            docker push ${env.ECR_REPO}:latest
                        """
                    }
                }
            }
        }

        stage('Deploy to EKS') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
                    sh """
                        kubectl apply -f k8s/namespace.yaml
                        kubectl apply -f k8s/scylladb.yaml
                        kubectl apply -f k8s/redis.yaml
                        sed 's|IMAGE_PLACEHOLDER|${env.ECR_REPO}:${IMAGE_TAG}|g' k8s/deployment.yaml | kubectl apply -f -
                        kubectl apply -f k8s/service.yaml
                        kubectl rollout status deployment/scylladb -n salary --timeout=180s
                        kubectl rollout status deployment/redis -n salary --timeout=60s
                        kubectl rollout status deployment/salary-api -n salary --timeout=120s
                    """
                    sh """
                        SCYLLA_POD=\$(kubectl get pod -n salary -l app=scylladb -o jsonpath='{.items[0].metadata.name}')
                        kubectl exec -n salary \$SCYLLA_POD -- cqlsh -e "CREATE KEYSPACE IF NOT EXISTS employee WITH replication = {'class':'SimpleStrategy','replication_factor':1};" || true
                        kubectl exec -n salary \$SCYLLA_POD -- cqlsh -e "USE employee; CREATE TABLE IF NOT EXISTS employee_salary (id text, process_date text, name text, salary float, status text, PRIMARY KEY (id, process_date)) WITH CLUSTERING ORDER BY (process_date DESC);" || true
                    """
                    script {
                        def lbHost = ""
                        timeout(time: 5, unit: 'MINUTES') {
                            waitUntil {
                                lbHost = sh(script: "kubectl get svc salary-api-svc -n salary -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'", returnStdout: true).trim()
                                return lbHost != ""
                            }
                        }
                        sh "kubectl set env deployment/salary-api APP_SERVER_URL=http://${lbHost} -n salary"
                        sh "kubectl rollout status deployment/salary-api -n salary --timeout=60s"
                        echo "App live at: http://${lbHost}"
                    }
                }
            }
        }

        stage('DAST') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        LB_HOST=$(kubectl get svc salary-api-svc -n salary -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
                        sleep 60
                        docker run --rm ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://$LB_HOST -I \
                            > zap-report.txt 2>&1 || true
                    '''
                }
            }
            post {
                always {
                    archiveArtifacts artifacts: 'zap-report.txt', allowEmptyArchive: true
                }
            }
        }

        stage('Verify') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
                    sh "kubectl get pods -n salary && kubectl get svc salary-api-svc -n salary"
                }
            }
        }
    }

    post {
        success { echo "SUCCESS: Salary API deployed - Build #${BUILD_NUMBER}" }
        failure { echo "FAILED: Check stage logs and reports." }
        always  { sh 'docker image prune -f || true' }
    }
}
