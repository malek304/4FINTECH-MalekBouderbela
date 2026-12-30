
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

        stage('SonarQube Analysis') {
            when {
                expression { false }
            }
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        withEnv([
                            'JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64',
                            'PATH+JAVA17=/usr/lib/jvm/java-17-openjdk-amd64/bin'
                        ]) {
                            sh '''
                                java -version
                                ./mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar \
                                -Dsonar.projectKey=DevOps-Backend \
                                -Dsonar.projectName=DevOps-Backend
                            '''
                        }
                    }
                }
            }
        }

        stage('Build Frontend') {
            steps {
                dir('frontend') {
                    sh '''
                        npm install
                        npm run build
                    '''
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    docker build -t "$BACKEND_IMAGE" -f backend/Dockerfile backend
                    docker build -t "$FRONTEND_IMAGE" -f frontend/Dockerfile frontend
                '''
            }
        }

        stage('Load Images into Minikube') {
            steps {
                sh '''
                    minikube image load "$BACKEND_IMAGE"
                    minikube image load "$FRONTEND_IMAGE"
                '''
            }
        }

        stage('Deploy Kubernetes') {
            steps {
                sh '''
                    kubectl set image deployment/backend backend="$BACKEND_IMAGE" -n "$NAMESPACE"
                    kubectl set image deployment/frontend frontend="$FRONTEND_IMAGE" -n "$NAMESPACE"

                    kubectl rollout status deployment/backend -n "$NAMESPACE" --timeout=600s
                    kubectl rollout status deployment/frontend -n "$NAMESPACE" --timeout=600s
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
            mail(
                to: 'malekbouderbela106@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
Bonjour,

Le pipeline CI/CD a termine avec succes !

Projet : ${env.JOB_NAME}
Build : #${env.BUILD_NUMBER}
Statut : SUCCESS

Etapes executees :
- Checkout GitHub
- Build Backend
- Build Frontend
- Build Docker Images
- Load Images into Minikube
- Deploy Kubernetes
- Verify Deployment

SonarQube est temporairement desactive.

Consulter Jenkins :
${env.BUILD_URL}
"""
            )

            echo "Email de succes envoye !"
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

