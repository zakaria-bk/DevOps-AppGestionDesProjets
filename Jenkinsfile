pipeline {
  agent any
  environment {
    DOCKERHUB_USER = 'zakariabouka'
    TAG = "${BUILD_NUMBER}"
  }
  stages {
    stage('Checkout') {
      steps { git branch: 'main', url: 'https://github.com/zakaria-bk/DevOps-AppGestionDesProjets.git' }
    }
    stage('SonarQube Analysis') {
      steps {
        dir('backend') {
          withSonarQubeEnv('sonarqube') {
            sh 'mvn -B clean package -DskipTests org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=gestion-projets-backend -Dsonar.projectName=gestion-projets-backend'
          }
        }
      }
    }
    stage('Build images') {
      steps {
        sh 'docker build -t $DOCKERHUB_USER/gestion-projets-backend:$TAG -t $DOCKERHUB_USER/gestion-projets-backend:latest ./backend'
        sh 'docker build -t $DOCKERHUB_USER/gestion-projets-frontend:$TAG -t $DOCKERHUB_USER/gestion-projets-frontend:latest ./frontend'
      }
    }
    stage('Push to Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo $DH_PASS | docker login -u $DH_USER --password-stdin'
          sh 'docker push $DOCKERHUB_USER/gestion-projets-backend:$TAG'
          sh 'docker push $DOCKERHUB_USER/gestion-projets-backend:latest'
          sh 'docker push $DOCKERHUB_USER/gestion-projets-frontend:$TAG'
          sh 'docker push $DOCKERHUB_USER/gestion-projets-frontend:latest'
        }
      }
    }
  }
  post {
    always { sh 'docker logout || true' }
  }
}
