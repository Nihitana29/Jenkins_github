pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/Nihitana29/Jenkins_github.git'
            }
        }

        stage('Build') {
            steps {
                sh 'echo Build OK'
            }
        }
    }
}
