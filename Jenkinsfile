pipeline {
    agent any
    stages {
        stage('Production Track') {
            when {
                branch 'main'
            }
            steps {
                echo 'Welcome to the Core Branch Production Pipeline'
            }
        }
        stage('Development Track') {
            when {
                branch 'feature-dev'
            }
            steps {
                echo 'Welcome to the Isolated Development Testing Track'
            }
        }
    }
}
