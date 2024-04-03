### maven User settings 설정. 
  

1. 이클립스 환경설정  윈도우를 오픈한다.
(mac인경우 :: Eclipse >> settings >> Maven >> User Settings ).  
  
<img width="500" alt="이클립스 Maven User Settings 설정" src="https://github.com/Team-Qry/.github/assets/8400461/bf6d50c4-15af-4be4-809c-0fcbe1b725a2">.  



  

2. user settings 의 "Browse 버튼"을 클릭하여 settings.xml 파일을 선택한다.   
   (microserver 프로젝트에서는 settings-microserver.xml 파일이다.) 
   
<img width="500" alt="스크린샷 2024-04-01 15 59 37" src="https://github.com/Team-Qry/.github/assets/8400461/5c7e43bf-49f5-4d23-8145-0bc56232beed">


  



settings.xml 파일은 local-resource 프로젝트에서 아래의 경로에 위치하고 있다.   
("local-resource경로"/config/maven/settings-microserver.xml)   

local-resource 프로젝트는 application을 실행에 필요한 core라이브러리, context 설정파일, 서드파티 설정을 관리하는 프로젝트 이다.      
사전에 local-resource 프로젝트가 임포트 되어 있어야 이번 작업을 진행할 수 있으므로
다음 링크에서 local-resource 프로젝트를 import 한후 진행해야 한다.   

(<a href="./import-[local‐resource-프로젝트]" >local-resource import하기</a>)   


아래는 local-resource 프로젝트에서 config 디렉토리의 구조이다.   

```bash
.                           :: local-resource 프로젝트의 경로
├── application-context
│   ├── dev
│   │   └── application-dev.yml
│   └── local
│       ├── application-datasource.yml
│       ├── application-etc.yml
│       ├── application-firebase.yml
│       ├── application-jwt.yml
│       ├── application-kafka.yml
│       ├── application-local.yml
│       ├── application-security.yml
│       ├── application-ssl.yml
│       └── application-web.yml
├── logback
│   ├── logback-config.xml
│   ├── logback-dev.properties
│   ├── logback-local.properties
│   └── logback-local2.properties
├── maven
│   ├── settings_core.xml
│   └── settings_microserver.xml     :: settings.xml 파일의 위치 
└── mybatis
    └── mybatis-config.xml
```
