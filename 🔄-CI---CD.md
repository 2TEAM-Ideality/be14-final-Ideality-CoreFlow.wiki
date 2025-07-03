### 📌 배포 개요

- **Github Actions** 로 자동적인 배포를 구축합니다.
- 프론트엔드와 백엔드 모두 Main Branch push가 일어날 때 발생하도록 설정합니다.
- 프론트엔드는 S3에 정적 웹 호스팅 을 위한 S3 업로드 발생합니다.
- 백엔드는 Elastic BeansTalk로 업로드 된 코드로 Application 실행합니다.
  이 과정에서, 블루와 그린으로 스위칭하기 위해 S3에 현재 배포 상태를 적는 Deploy.txt를 활용해
  그린 일때는 블루 환경에 있는 EC2에 jar 파일을 배포하며, 블루 일때는 그린 환경에 있는 환경에 
  EC2에 jar을 배포합니다. 이 후 프로그램이 잘 돌아가는지에 대한 확인은 Elastic beanstalk의
  로그 시스템으로 확인합니다.

<br> 

### 📁 전체 아키텍처 개요
```
GitHub (main push)
    └── GitHub Actions
          ├── [Frontend] → S3 정적 웹 호스팅 업로드
          └── [Backend] → Elastic Beanstalk Blue/Green 배포
```
<br>

### 🛠 기술 스택
| 항목            | 도구/서비스                                      |
|-----------------|--------------------------------------------------|
| CI/CD 플랫폼     | GitHub Actions                                  |
| 정적 웹 호스팅    | AWS S3 + (선택적으로 CloudFront 연동)            |
| 백엔드 배포      | AWS Elastic Beanstalk (Blue/Green 배포 전략 적용) |
| 상태 저장 방식    | S3의 `Deploy.txt` 파일을 활용한 상태 구분          |
| 배포 상태 모니터링 | Elastic Beanstalk의 로그 시스템 활용               |

