pipeline {
    agent any

    tools {
        maven "Maven"   // nom configuré dans Jenkins
        jdk "JDK-17"           // nom configuré dans Jenkins
    }
    environment {
        IMAGE_NAME = "student/mon-app"
        IMAGE_TAG  = "${env.BUILD_NUMBER}" // tag unique par build
    }
       stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Wajdbenameur1/wajd_benameur_4INFINI2.git',
                    credentialsId: 'github-credentials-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	'
            }
        }

        stage('Build Maven') {
            steps {
                sh "mvn clean package -DskipTests"
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
        stage('Docker: Build Image') {
            steps {
                script {
                    // Build image Docker à partir du Dockerfile à la racine
                    dockerImage = docker.build("${IMAGE_NAME}:${IMAGE_TAG}")
                }
            }
        }
            stage('Docker: Push to Docker Hub') {
            steps {
                script {
                    // Push image sur Docker Hub en utilisant les credentials Jenkins
                    docker.withRegistry('https://registry.hub.docker.com', 'dockerhub-credentials-dckr_pat_Ql-8FgjuRJ_EQxQstL6Wf8RJG3w') {
                        dockerImage.push()         // push avec numéro de build
                        dockerImage.push('latest') // push latest
                    }
                }
            }
        }
            stage('Cleanup') {
            steps {
                // Supprime les images temporaires pour libérer de l'espace
                sh "docker image rm ${IMAGE_NAME}:${IMAGE_TAG} || true"
                sh "docker image rm ${IMAGE_NAME}:latest || true"
            }
        }
   
           
    }

    post {
        success {
            echo "Build succeeded"
        }
        failure {
            echo "Build failed"
        }
    }
}
