## Continuous Integration

![ddangkong-dev-ci](https://github.com/user-attachments/assets/d18d5f9f-9a0c-42d7-ad82-16c762559304)

1. `feature` 브랜치에서 `develop` 브랜치로 Pull Request를 생성한다.
2. Github Actions에서 해당 이벤트를 trigger하여 work flow를 실행한다.
3. Gradle에서 test task를 실행한다.

## Continuous Deployment
![ddangkong-dev-cd](https://github.com/user-attachments/assets/1260e4a1-2724-4d56-99bf-fe980fea34ba)

1. `feature` 브랜치에서 `develop` 브랜치로 생성된 Pull Request를 머지한다.
2. Github Actions에서 해당 이벤트를 trigger하여 work flow를 실행한다.
3. Gradle에서 bootJar task를 실행하여 jar 파일을 생성한다.
4. docker image를 빌드한다.
5. docker hub에 image를 push한다.
6. self hosted runner에서 image를 pull한다.
7. API 컨테이너를 생성한 후 실행한다.
