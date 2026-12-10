pipeline{
    agent any
    tools{
        nodejs 'NodePortfolio'
    }

    environment {
        AWS_REGION     = 'us-east-1'
        AWS_ACCOUNT_ID = '361468264924'
        ECR_FRONTEND_REPO_NAME  = 'frontend-repo'
        IMAGE_TAG      = "${env.BUILD_NUMBER}"
        ECR_REGISTRY   = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        FRONTEND_IMAGE     = "${ECR_REGISTRY}/${ECR_FRONTEND_REPO_NAME}:${IMAGE_TAG}"
        ECS_CLUSTER     =  'portfolio-cluster'
        ECS_SERVICE     =  'portfolio-service'
        TASK_FAMILY     =  'portfolio-task-def'
    }

    stages{
        stage('Fetch Code'){
            steps{
                git branch: 'main', url: 'https://github.com/Rayyan-Arif/Portfolio.git'
            }
        }

        stage('Build & SonarQube Analysis') {
            steps {
                script{
                    def scannerHome = tool 'sonar8.0';
                    
                    withSonarQubeEnv('sonarserver') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=portfolio \
                            -Dsonar.projectName=portfolio \
                            -Dsonar.sources=./ \
                            -Dsonar.exclusions=**/node_modules/**,**/dist/**,**/build/** \
                        """
                    }
                }
            }
        }

        stage('Build docker images'){
            steps{
                sh "docker build -t ${FRONTEND_IMAGE} ."
            }
        }

        stage('Push to AWS ECR') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'synchubAWS'
                ]]) {
                    sh """
                        aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}
                        docker push ${FRONTEND_IMAGE}
                    """
                }
            }
        }

        stage('Remove Image From Jenkins'){
            steps{
                sh 'docker rmi -f $(docker images -a -q)'
            }
        }

        stage('Deploy to AWS'){
            steps{
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'synchubAWS'
                ]]) {
                    sh '''
                        # Get existing task definition
                        aws ecs describe-task-definition \
                            --task-definition $TASK_FAMILY \
                            --query taskDefinition \
                            --output json > task-definition.json

                        # Replace image with newly pushed ECR image
                        jq --arg IMAGE "$IMAGE_URI" \
                        --arg CONTAINER "$CONTAINER_NAME" \
                        '
                        .containerDefinitions |= map(
                            if .name == $CONTAINER
                            then .image = $IMAGE
                            else .
                            end
                        )
                        | del(.taskDefinitionArn, .revision, .status,
                                .requiresAttributes, .compatibilities,
                                .registeredAt, .registeredBy, .deregisteredAt)
                        ' task-definition.json > new-task-definition.json

                        # Register new task definition revision
                        NEW_TD_ARN=$(aws ecs register-task-definition \
                            --cli-input-json file://new-task-definition.json \
                            --query 'taskDefinition.taskDefinitionArn' \
                            --output text)

                        echo "New Task Definition: $NEW_TD_ARN"

                        # Update ECS service
                        aws ecs update-service \
                            --cluster $ECS_CLUSTER \
                            --service $ECS_SERVICE \
                            --task-definition $NEW_TD_ARN

                        # Wait for deployment completion
                        aws ecs wait services-stable \
                            --cluster $ECS_CLUSTER \
                            --services $ECS_SERVICE
                    '''
                }
            }
        }
    }
}
