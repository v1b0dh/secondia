pipeline {
    agent any
    options { timestamps(); disableConcurrentBuilds() }
    environment {
        DOCKER_IMAGE = 'DOCKERHUB_USERNAME/secondia'
        DOCKER_TAG = 'latest'
        SONARQUBE_SERVER = 'secondia-sonarqube'
        SONAR_CREDENTIALS = 'secondia-sonar-token'
        DOCKER_CREDENTIALS = 'secondia-dockerhub'
    }
    stages {
        stage('Checkout') { steps { checkout scm } }
        stage('Maven Build and Tests') {
            steps { bat 'mvn -B clean verify' }
            post { always { junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: false } }
        }
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv("${SONARQUBE_SERVER}") {
                    withCredentials([string(credentialsId: "${SONAR_CREDENTIALS}", variable: 'SONAR_TOKEN')]) {
                        bat 'mvn -B sonar:sonar -Dsonar.projectKey=secondia -Dsonar.projectName=secondia -Dsonar.host.url=%SONAR_HOST_URL% -Dsonar.token=%SONAR_TOKEN%'
                    }
                }
            }
        }
        stage('Quality Gate') {
            steps { timeout(time: 5, unit: 'MINUTES') { waitForQualityGate abortPipeline: true } }
        }
        stage('Docker Build') {
            steps {
                bat 'docker build -t %DOCKER_IMAGE%:%DOCKER_TAG% .'
                bat 'docker tag %DOCKER_IMAGE%:%DOCKER_TAG% %DOCKER_IMAGE%:%BUILD_NUMBER%'
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${DOCKER_CREDENTIALS}", usernameVariable: 'DOCKERHUB_USER', passwordVariable: 'DOCKERHUB_TOKEN')]) {
                    bat '''
                        @echo off
                        echo %DOCKERHUB_TOKEN% | docker login -u %DOCKERHUB_USER% --password-stdin
                        if errorlevel 1 exit /b 1
                        docker push %DOCKER_IMAGE%:%DOCKER_TAG%
                        if errorlevel 1 exit /b 1
                        docker push %DOCKER_IMAGE%:%BUILD_NUMBER%
                        if errorlevel 1 exit /b 1
                        docker logout
                    '''
                }
            }
        }
    }
    post {
        success { echo 'secondia: tests, SonarQube Quality Gate and Docker Hub push succeeded.' }
        failure { echo 'secondia pipeline failed. Review Console Output.' }
        always { echo 'secondia pipeline execution finished.' }
    }
}