pipeline {
    agent any

    tools {
        maven "Maven"
        jdk "JDK-17"
    }

    environment {
        IMAGE_NAME = "wajd376/mon-app"
        IMAGE_TAG  = "${env.BUILD_NUMBER}" // Tag unique pour chaque build
    }

    stages {

        // 1️⃣ Checkout du code depuis GitHub
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Wajdbenameur1/wajd_benameur_4INFINI2.git',
                    credentialsId: 'github-credentials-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'
            }
        }

        // 2️⃣ Build Maven
        stage('Build Maven') {
            steps {
                sh "mvn clean package -DskipTests"
            }
        }

        // 3️⃣ Archiver les artefacts
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        // 4️⃣ Build Docker image
        stage('Docker: Build Image') {
            steps {
                script {
                    dockerImage = docker.build("${IMAGE_NAME}:${IMAGE_TAG}")
                }
            }
        }

        // 5️⃣ Push Docker image sur Docker Hub
        stage('Docker: Push to Docker Hub') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', 'dockerhub-credentials') {
                        dockerImage.push()          // push avec numéro de build
                        dockerImage.push("latest")  // push aussi la version latest
                    }
                }
            }
        }

        // 6️⃣ Déploiement sur Kubernetes
        stage('Deploy to Kubernetes') {
            steps {
                withKubeConfig([credentialsId: 'kubeconfig-credentials']) {
                    // Déploiement MySQL
                    sh 'kubectl apply -f k8s/mysql-pvc.yaml'
                    sh 'kubectl apply -f k8s/mysql-secret.yaml'
                    sh 'kubectl apply -f k8s/mysql-deployment.yaml'
                    sh 'kubectl apply -f k8s/mysql-service.yaml'

                    // Déploiement Spring Boot
                    sh 'kubectl apply -f k8s/springboot-deployment.yaml'
                    sh 'kubectl apply -f k8s/springboot-service.yaml'
                }
            }
        }

        // 7️⃣ Nettoyage des images locales
        stage('Cleanup') {
            steps {
                sh "docker image rm ${IMAGE_NAME}:${IMAGE_TAG} || true"
                sh "docker image rm ${IMAGE_NAME}:latest || true"
            }
        }
    }

    // Actions après le pipeline
    post {
        success {
            echo "✅ Build, Docker push et déploiement Kubernetes réussis !"
        }
        failure {
            echo "❌ Pipeline échoué. Vérifie les logs pour plus de détails."
        }
    }
}
