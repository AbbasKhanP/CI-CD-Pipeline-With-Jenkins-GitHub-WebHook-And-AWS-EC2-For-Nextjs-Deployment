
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

                    sudo mkdir -p /var/www/nextjs-app

                    sudo chown -R jenkins:jenkins /var/www/nextjs-app

                    rsync -av --delete \
                    --exclude=.git \
                    --exclude=node_modules \
                    ./ /var/www/nextjs-app/

                    cd /var/www/nextjs-app

                    node -v
                    npm -v

                    npm install

                    npm run build
                '''
            }
        }
    }
}
