pipeline {
    agent { label 'node1'}
    stages {
        stage('Run script') {
            steps {
                sh 'chmod +x ./deploy.sh'
                sh './deploy.sh'
            }
        }
    }
}
