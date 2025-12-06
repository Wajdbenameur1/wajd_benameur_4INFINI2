pipeline {
    agent any

    tools {
        maven "Maven"
        jdk "JDK-17"
    }

    environment {
        IMAGE_NAME = "wajd376/mon-app"
        IMAGE_TAG  = "${env.BUILD_NUMBER}" // tag unique pour chaque build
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
                withEnv(['KUBECONFIG=/var/lib/jenkins/.minikube/config']) {
                sh '''
                # On dit explicitement à kubectl de faire confiance au CA de Minikube
                        mkdir -p ~/.kube
                        cp /var/lib/jenkins/.minikube/config ~/.kube/config
                    echo "Déploiement de MySQL et de l'application..."
                    
                    minikube kubectl -- apply -f k8s/mysql-secret.yaml
                    minikube kubectl -- apply -f k8s/mysql-pvc.yaml
                    minikube kubectl -- apply -f k8s/mysql-deployment.yaml
                    
                    echo "Attente que MySQL soit prêt (90 secondes)..."
                    sleep 90
                    
                    minikube kubectl -- apply -f k8s/student-app-deployment.yaml
                    
                    echo "Redémarrage du pod pour prendre la nouvelle image..."
                    minikube kubectl -- rollout restart deployment/student-app
                    
                    echo "Déploiement terminé avec succès !"
                '''
                }
            }
        }
        stage('Cleanup') {
            steps {
                sh "docker image rm ${IMAGE_NAME}:${IMAGE_TAG} || true"
                sh "docker image rm ${IMAGE_NAME}:latest || true"
            }
        }
    }

    post {
        success {
            echo "✅ Pipeline succeeded!"
        }
        failure {
            echo "❌ Pipeline échoué. Vérifie les logs pour plus de détails."
        }
    }
}
