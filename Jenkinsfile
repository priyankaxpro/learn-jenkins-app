pipeline {
    agent any

    stages {
        stage('Build') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                echo 'Hello World'
                node -v
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                echo 'Test stage'
                sh 'test -f build/index.html'
                sh 'npm test'
                '''
            }
        }

    }
}
