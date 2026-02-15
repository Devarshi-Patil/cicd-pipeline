pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                // Use GitHub credentials (if private)
                git credentialsId: 'github-creds', 
                    url: 'https://github.com/Devarshi-Patil/cicd-pipeline.git', 
                    branch: 'main'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker Image..."
                bat 'docker build -t attractive-site .'
            }
        }

        stage('Run Docker Container') {
            steps {
                echo "Stopping old container if exists..."
                bat 'docker stop attractive-site || exit 0'
                bat 'docker rm attractive-site || exit 0'

                echo "Running new container..."
                bat 'docker run -d -p 9090:80 --name attractive-site attractive-site'
            }
        }
    }

    post {
        success {
            echo "🎉 Pipeline completed successfully!"  
        }
        failure {
            echo "❌ Pipeline failed!"
        }
    }
}
