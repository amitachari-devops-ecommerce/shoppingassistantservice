pipeline {
agent any


environment {
    IMAGE_NAME = "amitachari/shoppingassistantservice:${GIT_COMMIT}"
}

stages {

    stage('Git Checkout') {
        steps {
            git url: 'https://github.com/amitachari-devops-ecommerce/shoppingassistantservice.git', branch: 'main'
        }
    }

    stage('Docker Build') {
        steps {
            sh '''
                printenv
                docker build -t ${IMAGE_NAME} .
            '''
        }
    }

    stage('Login to Docker Hub') {
        steps {
            withCredentials([usernamePassword(
                credentialsId: 'docker_cred',
                usernameVariable: 'DOCKER_USERNAME',
                passwordVariable: 'DOCKER_PASSWORD'
            )]) {
                sh "echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin"
            }
        }
    }

    stage('Push to Docker Hub') {
        steps {
            sh "docker push ${IMAGE_NAME}"
        }
    }

}

post {
    always {
        sh "docker rmi ${IMAGE_NAME} || true"
        sh "docker logout || true"
    }
    success {
        echo "Build and push successful: ${IMAGE_NAME}"
    }
    failure {
        echo "Pipeline failed. Check the logs above."
    }
}


}
