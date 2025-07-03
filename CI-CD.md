- Github Actions로 자동적인 배포를 구축합니다.
- 프론트엔드와 백엔드 모두 Main Branch pust가 일어날 때 발생하도록 설정합니다.
- 프론트엔드는 S3에 정적 웹 호스팅을 위한 S3 업로드 발생합니다.
- 백엔드는 Elastic BeansTalk로 업로드 된 코드로 Application 실행합니다.
  이 과정에서, 블루와 그린으로 스위칭하기 위해 S3에 현재 배포 상태를 적는 Deploy.txt를 활용해
  그린 일때는 블루 환경에 있는 EC2에 jar 파일을 배포하며, 블루 일때는 그린 환경에 있는 환경에 
  EC2에 jar을 배포합니다. 이 후 프로그램이 잘 돌아가는지에 대한 확인은 Elastic beanstalk의
  로그 시스템으로 확인합니다.