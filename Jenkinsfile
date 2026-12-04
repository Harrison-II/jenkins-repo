pipeline {
    agent { label 'node2'}
    stages {
        stage('Run script') {
            steps {
                sh 'chmod +x ./deploy.sh'
                sh './deploy.sh'
            }
        }
    }
}
