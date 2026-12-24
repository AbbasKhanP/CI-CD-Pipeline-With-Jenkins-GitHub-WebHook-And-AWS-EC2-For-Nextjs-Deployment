
pipeline {
    agent any

    stages {

        stage('Clean Workspace') {
            steps {
                echo 'Cleaning Jenkins Workspace'
                deleteDir()
            }
        }

        stage('Clone Repo') {
            steps {
                echo 'Cloning the repo'
                git branch: 'main',
                    url: 'https://github.com/AbbasKhanP/JenkinsAwsWebhookGithub'
            }
        }


stage('Deploy to EC2') {
    steps {
        echo 'Deploying to EC2'

        sh '''
            set -e

            APP_DIR="/var/www/nextjs-app"

            mkdir -p $APP_DIR

            rsync -av --delete \
                --exclude='.git' \
                --exclude='node_modules' \
                ./ $APP_DIR/

            cd $APP_DIR

            npm install
            npm run build

            echo "Deployment completed successfully!"
        '''
    }
}

    }
}
