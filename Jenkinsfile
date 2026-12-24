pipeline {
    agent any

    environment {
        BACKEND_IMAGE = "devops-backend:${BUILD_NUMBER}"
        FRONTEND_IMAGE = "devops-frontend:${BUILD_NUMBER}"
        NAMESPACE = "devops"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean package -DskipTests'
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh 'npm ci'
                    sh 'npm run build'
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker build -t "$BACKEND_IMAGE" ./backend'
                sh 'docker build -t "$FRONTEND_IMAGE" ./frontend'
            }
        }

        stage('Load Images into Minikube') {
            steps {
                sh 'sudo /usr/local/sbin/jenkins-minikube-image-load "$BACKEND_IMAGE"'
                sh 'sudo /usr/local/sbin/jenkins-minikube-image-load "$FRONTEND_IMAGE"'
            }
        }

        stage('Deploy Kubernetes') {
            steps {
                sh '''
                    kubectl set image deployment/backend backend="$BACKEND_IMAGE" -n "$NAMESPACE"
                    kubectl set image deployment/frontend frontend="$FRONTEND_IMAGE" -n "$NAMESPACE"

                    kubectl rollout status deployment/backend -n "$NAMESPACE" --timeout=180s
                    kubectl rollout status deployment/frontend -n "$NAMESPACE" --timeout=180s
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'kubectl get pods,services,deployments -n "$NAMESPACE"'
            }
        }
    }

    post {
        success {
            echo 'CI/CD termine avec succes !'
        }
        failure {
            echo 'Echec du pipeline. Consulter les logs.'
        }
    }
}
