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
                withEnv(["KUBECONFIG=/var/lib/jenkins/.kube/config"]) {
                    sh 'kubectl apply -f k8s/mysql-secret.yaml'
                    sh 'kubectl apply -f k8s/mysql-pvc.yaml'
                    sh 'kubectl apply -f k8s/mysql-deployment.yaml'
                    sh 'kubectl apply -f k8s/springboot-deployment.yaml'
                    sh 'kubectl rollout status deployment/mysql'

                }
            }
        }

        stage('Cleanup') {
            steps {
                sh "docker image rm ${IMAGE_NAME}:${IMAGE_TAG} || true"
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
