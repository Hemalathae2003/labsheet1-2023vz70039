pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                bat 'pip install pytest'
                bat 'pytest'
            }
        }

        stage('Package') {
            steps {
                bat '''
                python setup.py bdist_wheel
                '''
            }
        }
    }
}
