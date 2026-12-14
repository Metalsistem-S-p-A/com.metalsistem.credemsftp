pipeline {
    agent {
        label 'master'
    }

    options {
        timestamps()
    }

    stages {
        stage('Build') {
            steps {
                sh '''
                    mvn clean verify  
            '''
            }
        }
    }
}
