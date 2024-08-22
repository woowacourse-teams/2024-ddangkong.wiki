## Continuous Integration

![ddangkong-prod-ci](https://github.com/user-attachments/assets/b9c26fdf-fddb-482c-b2b0-b1fdb0b00299)

1. `develop` 브랜치에서 `main` 브랜치로 Pull Request를 생성한다.
2. Github Actions에서 해당 이벤트를 trigger하여 work flow를 실행한다.
3. Gradle에서 test task를 실행한다.

## Continuous Deployment
![ddangkong-prod-cd](https://github.com/user-attachments/assets/6afa5bf1-04ad-4ba8-9094-e901bf9c8257)

1. `develop` 브랜치에서 `main` 브랜치로 생성된 Pull Request를 머지한다.
2. Github Actions에서 해당 이벤트를 trigger하여 work flow를 실행한다.
3. Gradle에서 bootJar task를 실행하여 jar 파일을 생성한다.
4. jar 파일을 실행한다.