pipeline {
    agent any

    tools {
        maven "Maven"
        jdk "JDK-17"
    }

    environment {
        IMAGE_NAME = "wajd376/mon-app"
        IMAGE_TAG  = "${env.BUILD_NUMBER}" // tag unique pour chaque build
        KUBE_NAMESPACE = "wajd-ns"          // namespace Kubernetes
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Wajdbenameur1/wajd_benameur_4INFINI2.git',
                    credentialsId: 'github-credentials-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'
            }
        }

        stage('Build Maven') {
            steps {
                sh "mvn clean package -DskipTests"
            }
        }
        stage('SonarQube Analysis') {
            environment {
                SONAR_HOST_URL = 'http://localhost:9000/'
                SONAR_AUTH_TOKEN = credentials('sonar-token-id')
            }
            steps {
                sh "mvn sonar:sonar -Dsonar.host.url=$SONAR_HOST_URL -Dsonar.login=$SONAR_AUTH_TOKEN"
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        stage('Docker: Build Image') {
            steps {
                script {
                    dockerImage = docker.build("${IMAGE_NAME}:${IMAGE_TAG}")
                }
            }
        }

        stage('Docker: Push to Docker Hub') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', 'dockerhub-credentials') {
                        dockerImage.push()                  // push avec numéro de build
                        dockerImage.push("latest")          // push avec tag latest
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                  withEnv(["KUBECONFIG=/home/jenkins/.kube/config"]) {
                    sh "kubectl apply -f k8s/mysql-pvc.yaml -n ${KUBE_NAMESPACE}"
                    
                    sh "kubectl apply -f k8s/mysql-secret.yaml -n ${KUBE_NAMESPACE}"
                    sh "kubectl apply -f k8s/mysql-deployment.yaml -n ${KUBE_NAMESPACE}"
                    sh "kubectl apply -f k8s/mysql-service.yaml -n ${KUBE_NAMESPACE}"

                    // Déploiement Spring Boot
                    sh "kubectl apply -f k8s/spring-deployment.yaml -n ${KUBE_NAMESPACE}"
                    sh "kubectl apply -f k8s/spring-service.yaml -n ${KUBE_NAMESPACE}"

                    // Optionnel : attendre que les pods soient prêts
                    sh "kubectl rollout status deployment/spring-deployment -n ${KUBE_NAMESPACE}"

                }
                }
            }
        }

        stage('Cleanup Local Docker Images') {
            steps {
                sh "docker image rm ${IMAGE_NAME}:${IMAGE_TAG} || true"
                sh "docker image rm ${IMAGE_NAME}:latest || true"
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline succeeded! Application déployée sur Kubernetes."
        }
        failure {
            echo "❌ Pipeline échoué. Vérifie les logs pour plus de détails."
        }
    }
}
