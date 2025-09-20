pipeline {
  agent any
  stages {
    stage('Build Docker Image') {
      steps {
        sh 'docker build -t apache-demo:${BUILD_NUMBER} .'
      }
    }
    stage('Run Container') {
      steps {
        sh '''
          docker rm -f apache-demo || true
          docker run -d --name apache-demo -p 8083:80 apache-demo:${BUILD_NUMBER}
        '''
      }
    }
    stage('Test Container') {
      steps {
        sh 'curl -f http://localhost:8083'
      }
    }
  }
}

