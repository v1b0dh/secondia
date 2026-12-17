# secondia
Java 17 Maven application for Jenkins CI/CD: automated unit tests, SonarQube analysis and Quality Gate, Docker image build, and Docker Hub publishing.

## Run locally
Requirements: JDK 17+, Maven 3.8+, Docker (for container steps).
```bash
mvn clean verify
java -jar target/secondia.jar
docker build -t secondia:local .
docker run --rm secondia:local
```

## Jenkins agent requirements
This Jenkinsfile uses Windows `bat` commands. The agent needs JDK 17+, Maven, Git and Docker CLI on PATH, with Docker Engine running.

Install Jenkins plugins: Pipeline, Git, SonarQube Scanner for Jenkins, Credentials Binding, JUnit.

## Jenkins configuration
1. Manage Jenkins → System → SonarQube servers: server name `secondia-sonarqube`, URL `http://localhost:9000` (or an address reachable by the agent).
2. Add credentials:
   - Secret text ID `secondia-sonar-token`: SonarQube user token.
   - Username/password ID `secondia-dockerhub`: Docker Hub username and access token.
3. Replace `DOCKERHUB_USERNAME` in Jenkinsfile with your Docker Hub username. Docker Hub repository must be named `secondia`.
4. Create SonarQube project key/name `secondia`. Configure webhook URL `http://JENKINS_URL/sonarqube-webhook/` for the Quality Gate callback.
5. Create a Pipeline job named `secondia`, Pipeline script from SCM, Git URL `https://github.com/v1b0dh/secondia.git`, branch `*/main`, script path `Jenkinsfile`.

Pipeline: checkout → Maven verify/tests → SonarQube analysis → Quality Gate → Docker build → Docker Hub push. Docker publishing does not run if tests or Quality Gate fail.

If Jenkins runs inside a container, `localhost:9000` points to the Jenkins container, not the Windows host. Use a SonarQube URL reachable from the agent.

Published tags: `DOCKERHUB_USERNAME/secondia:latest` and `DOCKERHUB_USERNAME/secondia:<build-number>`. Never commit tokens or passwords.