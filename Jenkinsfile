pipeline {
    agent any

    tools {
        maven "Maven"
        jdk "JDK-17"
    }

    environment {
        IMAGE_NAME = "wajd376/mon-app"
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
    }

    stages {
        // 1. Récupération du code
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Wajdbenameur1/wajd_benameur_4INFINFI2.git',
                    credentialsId: 'github-credentials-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'
            }
        }

        // 2. Build Maven
        stage('Build Maven') {
            steps {
                sh "mvn clean package -DskipTests"
            }
        }

        // 3. Archive du JAR (pour la trace)
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        

        // 5. Docker Build & Push
        stage('Docker Build & Push') {
            steps {
                script {
                    dockerImage = docker.build("${IMAGE_NAME}:${IMAGE_TAG}")
                    docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-credentials') {
                        dockerImage.push()
                        dockerImage.push("latest")
                    }
                }
            }
        }

        // 6. Déploiement Kubernetes (sans kubeconfig, sans credential !)
        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    # Utilisation directe de minikube kubectl --> aucun credential requis
                    minikube kubectl -- apply -f k8s/mysql-secret.yaml
                    minikube kubectl -- apply -f k8s/mysql-pvc.yaml
                    minikube kubectl -- apply -f k8s/mysql-deployment.yaml
                    
                    echo "Attente du démarrage de MySQL (90s)..."
                    sleep 90
                    
                    # Forcer le pull de la dernière image
                    minikube kubectl -- rollout restart deployment student-app || true
                    minikube kubectl -- apply -f k8s/student-app-deployment.yaml
                '''
            }
        }
    }

    post {
        always {
            sh "docker image rm ${IMAGE_NAME}:${IMAGE_TAG} || true"
            sh "docker image rm ${IMAGE_NAME}:latest || true"
        }
        success {
            echo "Pipeline CI/CD COMPLET et DÉPLOIEMENT KUBERNETES RÉUSSI !"
        }
        failure {
            echo "Pipeline échoué"
        }
    }
}