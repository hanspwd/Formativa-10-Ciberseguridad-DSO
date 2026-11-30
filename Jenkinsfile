pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'python3 -m py_compile hola.py'
            }
        }
        stage('Test') {
            steps {
                sh 'python3 -m unittest discover -v'
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    mkdir -p despliegue
                    cp hola.py despliegue/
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
