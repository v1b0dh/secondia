
pipeline {
    agent any

    tools {
        jdk 'jdk-25'
        maven 'Maven3'
    }

    environment {
        DOCKER_IMAGE = 'bleh67/secondia'
        DOCKER_TAG = 'latest'
        SONARQUBE_SERVER = 'secondia-sonarqube'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build and Tests') {
            steps {
                bat 'mvn -B clean verify'
            }
        }

        stage('Docker Build') {
            steps {
                bat '''
                    docker build -t %DOCKER_IMAGE%:%DOCKER_TAG% .
                    if errorlevel 1 exit /b 1

                    docker tag %DOCKER_IMAGE%:%DOCKER_TAG% %DOCKER_IMAGE%:%BUILD_NUMBER%
                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                bat '''
                    docker push %DOCKER_IMAGE%:%DOCKER_TAG%
                    if errorlevel 1 exit /b 1

                    docker push %DOCKER_IMAGE%:%BUILD_NUMBER%
                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv("${SONARQUBE_SERVER}") {
                    withCredentials([
                        string(
                            credentialsId: 'secondia-sonar-token',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        bat '''
                            mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar ^
                            -Dsonar.projectKey=secondia ^
                            -Dsonar.token=%SONAR_TOKEN%
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
    }
}
