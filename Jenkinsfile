pipeline {
    agent any
    
    environment {
        APP_NAME = 'demo-app'
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo "✅ Checking out branch: ${env.GIT_BRANCH}"
            }
        }
        
        stage('Build') {
            steps {
                echo "🔨 Building ${APP_NAME} on ${env.GIT_BRANCH} branch"
                sh 'echo "Build completed successfully!"'
            }
        }
        
        stage('Test') {
            steps {
                echo "🧪 Running tests on ${env.GIT_BRANCH}"
                sh 'echo "All tests passed!"'
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    if (env.GIT_BRANCH == 'origin/main' || env.BRANCH_NAME == 'main') {
                        echo "🚀 Deploying to PRODUCTION"
                        echo "✅ Deployment to Production completed!"
                    } 
                    else if (env.GIT_BRANCH == 'origin/develop' || env.BRANCH_NAME == 'develop') {
                        echo "🌿 Deploying to DEVELOPMENT environment"
                        echo "✅ Deployment to Dev completed!"
                    } 
                    else {
                        echo "📦 Deploying to Test environment"
                    }
                }
            }
        }
    }
    
    post {
        success {
            echo "🎉 Pipeline completed successfully for ${env.GIT_BRANCH}"
        }
        failure {
            echo "❌ Pipeline failed for ${env.GIT_BRANCH}"
        }
    }
}