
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
	        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh '''
                            ./mvnw sonar:sonar \
                            -Dsonar.projectKey=DevOps-Backend \
                            -Dsonar.projectName=DevOps-Backend
                        '''
                    }
                }
            }
        }
        }
    }

    post {

        success {
            mail(
                to: 'malekbouderbala106@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
Bonjour,

Le pipeline CI/CD a termine avec succes !

Projet : ${env.JOB_NAME}
Build : #${env.BUILD_NUMBER}
Statut : SUCCESS

Toutes les etapes ont ete executees avec succes :
- Checkout GitHub
- Build Backend
- Build Frontend
- Build Docker Images
- Load Images into Minikube
- Deploy Kubernetes
- Verify Deployment

Consulter Jenkins :
${env.BUILD_URL}
"""
            )

            echo 'Email de succes envoye !'
        }

        failure {
            mail(
                to: 'malekbouderbala106@gmail.com',
                subject: "FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
Bonjour,

Le pipeline CI/CD a echoue !

Projet : ${env.JOB_NAME}
Build : #${env.BUILD_NUMBER}
Statut : FAILURE

Veuillez consulter les logs Jenkins pour identifier le probleme.

Consulter Jenkins :
${env.BUILD_URL}
"""
            )

            echo "Email d'echec envoye !"
        }
    }
}

