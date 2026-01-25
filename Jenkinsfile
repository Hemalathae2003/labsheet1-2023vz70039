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
                bat 'python --version'
                bat 'python -m pip install --upgrade pip'
                bat 'python -m pip install pytest'
                bat 'python -m pytest'
            }
        }

        stage('Package') {
            steps {
                bat 'python setup.py bdist_wheel'
            }
        }
    }
}
