pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'python3 -m py_compile hola.py app.py'
      }
    }
    stage('Test') {
      steps {
        sh 'python3 -m unittest discover -v'
      }
    }
    stage('SonarQube Analysis') {
      steps {
        script {
          def scannerHome = tool 'SonarScanner-DSO'
          withSonarQubeEnv('SonarQube-DSO') {
            sh "\"${scannerHome}/bin/sonar-scanner\" -Dsonar.token=${SONAR_AUTH_TOKEN}"
          }
        }
      }
    }
    stage('Deploy') {
      steps {
        sh '''
          mkdir -p despliegue
          cp hola.py despliegue/hola.py
          python3 despliegue/hola.py
        '''
      }
    }
  }
  post {
    success { echo 'PIPELINE COMPLETADO CORRECTAMENTE' }
    failure { echo 'ERROR EN LA EJECUCION DEL PIPELINE' }
  }
}
