
pipeline {
    agent any

    tools {
        jdk 'jdk-25'
        maven 'Maven3'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKER_IMAGE = 'bleh67/secondia'
        DOCKER_TAG = 'latest'
        SONARQUBE_SERVER = 'secondia-sonarqube'
        SONAR_CREDENTIALS = 'secondia-sonar-token'
        DOCKER_CREDENTIALS = 'secondia-dockerhub'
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
            post {
                always {
                    junit testResults: 'target/surefire-reports/*.xml',
                          allowEmptyResults: false
                }
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t %DOCKER_IMAGE%:%DOCKER_TAG% .'
                bat 'docker tag %DOCKER_IMAGE%:%DOCKER_TAG% %DOCKER_IMAGE%:%BUILD_NUMBER%'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'secondia-dockerhub',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    powershell '''
                        $ErrorActionPreference = "Stop"

                        Write-Host "Docker Hub username: $env:DOCKERHUB_USER"
                        Write-Host "Token length: $($env:DOCKERHUB_TOKEN.Length)"

                        $env:DOCKERHUB_TOKEN |
                            docker login --username $env:DOCKERHUB_USER --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            exit $LASTEXITCODE
                        }

                        Write-Host "Docker login successful."

                        docker push "$env:DOCKER_IMAGE`:$env:DOCKER_TAG"

                        if ($LASTEXITCODE -ne 0) {
                            exit $LASTEXITCODE
                        }

                        docker push "$env:DOCKER_IMAGE`:$env:BUILD_NUMBER"

                        if ($LASTEXITCODE -ne 0) {
                            exit $LASTEXITCODE
                        }

                        docker logout
                    '''
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv("${SONARQUBE_SERVER}") {
                    withCredentials([
                        string(
                            credentialsId: "${SONAR_CREDENTIALS}",
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        bat '''
                            mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar -Dsonar.projectKey=secondia -Dsonar.projectName=secondia -Dsonar.host.url=%SONAR_HOST_URL% -Dsonar.token=%SONAR_TOKEN%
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

    post {
        success {
            echo 'secondia: Maven tests, Docker build, Docker Hub push, SonarQube analysis and Quality Gate succeeded.'
        }

        failure {
            echo 'secondia pipeline failed. Check the failed stage in the console output.'
        }

        always {
            echo 'secondia pipeline execution finished.'
        }
    }
}
