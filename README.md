# CI/CD Pipelines for Java Applications on AWS

This repository contains Jenkins pipeline configurations for building, testing, and deploying Java applications to AWS environments using Infrastructure as Code principles.

## Features

- **Java/Maven Build Pipeline**: Complete CI/CD for Spring Boot or Java applications
- **AWS Integration**: ECR, ECS, and EC2 deployment options
- **Multi-Environment Deployment**: Automated staging and production deployments
- **Docker Containerization**: Build and push container images
- **Branch-based Workflows**: Different pipelines for different branches

## Pipeline Overview

### Environment Variables
```groovy
AWS_REGION = 'us-east-1'
S3_BUCKET = 'your-deployment-bucket'
APPLICATION_NAME = 'java-app'
BUILD_VERSION = BUILD_NUMBER
```

### Pipeline Stages

1. **Checkout**: Source code retrieval
2. **Setup Java & Maven**: Environment preparation
3. **Build**: Maven compilation
4. **Unit Tests**: JUnit test execution with reports
5. **Package**: JAR creation
6. **Code Quality**: Static analysis (SonarQube ready)
7. **Docker Build**: Container image creation
8. **ECR Push**: AWS container registry upload
9. **Deploy to Staging**: ECS/EC2 deployment for dev/staging branches
10. **Integration Tests**: End-to-end testing
11. **Deploy to Production**: Production deployment for main branch
12. **Health Checks**: Post-deployment verification

## Prerequisites

### Jenkins Setup
- Jenkins 2.0+
- Required plugins:
  - Pipeline
  - AWS Steps
  - Docker Pipeline
  - JUnit
  - Git

### AWS Configuration
- AWS credentials configured in Jenkins
- ECR repository permissions
- ECS cluster and services (for container deployment)
- EC2 instances with proper IAM roles (for traditional deployment)

### Application Requirements
- `pom.xml` with Maven configuration
- `Dockerfile` for containerization
- Unit tests in `src/test/java/`

## AWS Deployment Options

### Option 1: ECS (Elastic Container Service)
- Containerized deployment
- Auto-scaling capabilities
- Load balancer integration
- Blue-green deployment ready

### Option 2: EC2 (Elastic Compute Cloud)
- Traditional server deployment
- SSH-based deployment
- System Manager integration
- Cost-effective for small applications

### Option 3: CodeDeploy
- AWS native deployment service
- In-place or blue-green strategies
- Rollback capabilities
- Integration with Auto Scaling

## Configuration

### Environment-Specific Variables
Update these variables in your Jenkins pipeline:

```groovy
environment {
    AWS_REGION = 'us-east-1'  // Your AWS region
    S3_BUCKET = 'my-deploy-bucket'  // S3 bucket for artifacts
    APPLICATION_NAME = 'my-java-app'  // Application identifier
    AWS_ACCOUNT_ID = '123456789012'  // Your AWS account ID
}
```

### Branch Strategy
- `main`: Production deployments
- `develop`/`staging`: Staging environment
- Feature branches: Build and test only

## Usage

1. **Fork/Clone** this repository
2. **Update** environment variables for your AWS account
3. **Create** Jenkins pipeline job pointing to your repo
4. **Configure** AWS credentials in Jenkins
5. **Push** code changes to trigger builds

## Customization Examples

### Adding Database Migration
```groovy
stage('Database Migration') {
    steps {
        sh 'mvn flyway:migrate'
    }
}
```

### Adding Security Scanning
```groovy
stage('Security Scan') {
    steps {
        sh 'mvn org.owasp:dependency-check-maven:check'
    }
}
```

### Slack Notifications
```groovy
post {
    success {
        slackSend channel: '#deployments',
                  message: "Java app deployed to ${env.BRANCH_NAME}"
    }
}
```

## Best Practices

- **Immutable Infrastructure**: Use containers for consistency
- **Infrastructure as Code**: Define AWS resources with Terraform/CloudFormation
- **Secrets Management**: Use AWS Secrets Manager or Parameter Store
- **Monitoring Integration**: Add CloudWatch alarms and dashboards
- **Rollback Strategy**: Implement automated rollback on failures

## Troubleshooting

### Common Issues
- **AWS Credentials**: Ensure Jenkins has proper IAM permissions
- **Docker Permissions**: Jenkins user needs Docker access
- **Maven Dependencies**: Check repository access and proxy settings
- **ECS Deployment**: Verify cluster and service configurations

### Logs and Debugging
- Enable detailed logging in pipeline steps
- Use `try-catch` blocks for error handling
- Archive build artifacts for analysis

## Contributing

1. Fork the repository
2. Create feature branch
3. Add pipeline improvements
4. Test with sample Java project
5. Submit pull request

## License

MIT License - see LICENSE file