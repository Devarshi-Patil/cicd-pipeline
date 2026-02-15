pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                // Use GitHub credentials
                git credentialsId: 'github-creds', 
                    url: 'https://github.com/Devarshi-Patil/cicd-pipeline.git', 
                    branch: 'main'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker Image..."
                sh 'docker build -t attractive-site .'
            }
        }

        stage('Run Docker Container') {
            steps {
                echo "Stopping old container if exists..."
                sh 'docker stop attractive-site || true'
                sh 'docker rm attractive-site || true'

                echo "Running new container..."
                sh 'docker run -d -p 8080:80 --name attractive-site attractive-site'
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
