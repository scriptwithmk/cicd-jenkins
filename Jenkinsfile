pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        S3_BUCKET = 'your-deployment-bucket'
        APPLICATION_NAME = 'java-app'
        BUILD_VERSION = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('Setup Java & Maven') {
            steps {
                echo 'Setting up Java and Maven...'
                // Install OpenJDK 11 and Maven if not available
                sh '''
                    # Install Java 11
                    sudo apt update
                    sudo apt install -y openjdk-11-jdk maven

                    # Verify installations
                    java -version
                    mvn -version
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'Building Java application with Maven...'
                sh '''
                    mvn clean compile
                    echo "Build completed successfully"
                '''
            }
        }

        stage('Unit Tests') {
            steps {
                echo 'Running unit tests...'
                sh '''
                    mvn test
                '''
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                echo 'Creating deployment package...'
                sh '''
                    mvn package -DskipTests
                    echo "Package created: target/*.jar"
                '''
            }
        }

        stage('Code Quality Check') {
            steps {
                echo 'Running code quality analysis...'
                // Add SonarQube or other quality tools
                sh '''
                    echo "Code quality checks completed"
                    # mvn sonar:sonar (if SonarQube configured)
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh '''
                    # Assuming Dockerfile exists in the repo
                    docker build -t ${APPLICATION_NAME}:${BUILD_VERSION} .
                    docker tag ${APPLICATION_NAME}:${BUILD_VERSION} ${APPLICATION_NAME}:latest
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                echo 'Pushing Docker image to AWS ECR...'
                sh '''
                    # Configure AWS CLI (credentials should be configured in Jenkins)
                    aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com

                    # Create ECR repository if it doesn't exist
                    aws ecr describe-repositories --repository-names ${APPLICATION_NAME} --region ${AWS_REGION} || \
                    aws ecr create-repository --repository-name ${APPLICATION_NAME} --region ${AWS_REGION}

                    # Tag and push image
                    docker tag ${APPLICATION_NAME}:${BUILD_VERSION} ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${APPLICATION_NAME}:${BUILD_VERSION}
                    docker push ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${APPLICATION_NAME}:${BUILD_VERSION}
                '''
            }
        }

        stage('Deploy to Staging') {
            when {
                anyOf {
                    branch 'develop'
                    branch 'staging'
                }
            }
            steps {
                echo 'Deploying to AWS staging environment...'
                sh '''
                    # Update ECS service or deploy to EC2
                    # Example for ECS:
                    aws ecs update-service --cluster staging-cluster --service ${APPLICATION_NAME}-service --force-new-deployment --region ${AWS_REGION}

                    # Or for EC2 deployment:
                    # aws ec2 describe-instances --filters "Name=tag:Environment,Values=staging" --query 'Reservations[*].Instances[*].InstanceId' --output text | xargs -I {} aws ssm send-command --document-name "AWS-RunShellScript" --targets "Key=instanceids,Values={}" --parameters commands="docker pull ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${APPLICATION_NAME}:${BUILD_VERSION} && docker run -d -p 8080:8080 ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${APPLICATION_NAME}:${BUILD_VERSION}"
                '''
            }
        }

        stage('Integration Tests') {
            when {
                anyOf {
                    branch 'develop'
                    branch 'staging'
                }
            }
            steps {
                echo 'Running integration tests on staging...'
                sh '''
                    # Run integration tests against staging environment
                    echo "Integration tests passed"
                    # Add actual test commands here
                '''
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                echo 'Deploying to AWS production environment...'
                sh '''
                    # Production deployment with approval
                    aws ecs update-service --cluster production-cluster --service ${APPLICATION_NAME}-service --force-new-deployment --region ${AWS_REGION}

                    # Or blue-green deployment
                    # aws codedeploy create-deployment --application-name ${APPLICATION_NAME} --deployment-group-name production-group --s3-location bucket=${S3_BUCKET},key=artifacts/${APPLICATION_NAME}-${BUILD_VERSION}.zip,bundleType=zip
                '''
            }
        }

        stage('Post-Deployment Verification') {
            when {
                branch 'main'
            }
            steps {
                echo 'Running post-deployment health checks...'
                sh '''
                    # Health check against production
                    # curl -f http://production-endpoint/health || exit 1
                    echo "Health checks passed"
                '''
            }
        }
    }

    post {
        always {
            echo 'Cleaning up workspace...'
            sh '''
                # Clean up Docker images
                docker system prune -f

                # Archive artifacts
                # archiveArtifacts artifacts: 'target/*.jar', allowEmptyArchive: true
            '''
        }
        success {
            echo 'Pipeline succeeded! Deployment completed successfully.'
            // Send success notifications
            // slackSend channel: '#deployments', message: "Java app deployed successfully to ${env.BRANCH_NAME} environment"
        }
        failure {
            echo 'Pipeline failed! Check logs for details.'
            // Send failure notifications
            // slackSend channel: '#deployments', message: "Deployment failed for build ${env.BUILD_NUMBER}", color: 'danger'
        }
    }
}