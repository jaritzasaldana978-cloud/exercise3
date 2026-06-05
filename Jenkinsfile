pipeline {
    agent {
        docker {
            image 'alpine'
        }
    }

    stages {
        stage('Run') {
            steps {
                sh 'echo this is the main branch'
                sh 'sleep 120'
            }
        }
    }
}