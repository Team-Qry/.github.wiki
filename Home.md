# Microserver 프레임워크 개발 가이드 

스프링부트 백엔드 API 서버를 효율적으로 개발하기 위한 프레임워크를 제공하고, 
그에 대한 가이드를 제공하는 것이 목적입니다.
이번 페이지에서는 기본적인 스펙과 디렉토리구조, 패키지 구조를 살펴보겠습니다.

### 개발환경
- *JDK 11*
- *Oracle*
- *Spring boot 2.7.8*
- *myBatis 2.3.0*
- *springdoc-openapi-ui 1.7.0*      
```bash
<parent>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-parent</artifactId>
	<version>2.7.8</version>
</parent>
<dependency>
	<groupId>org.mybatis.spring.boot</groupId>
	<artifactId>mybatis-spring-boot-starter</artifactId>
	<version>2.3.0</version>
</dependency>
<dependency>
	<groupId>org.springdoc</groupId>
	<artifactId>springdoc-openapi-ui</artifactId>
	<version>1.7.0</version>
</dependency>
```



### 기본 패키지 구조 
```bash
src
├─ main
│   ├─ java
│   │   └─ com
│   │       └─ qry
│   │           └─ microserver
│   │               └─ adm
│   │                   └─ domain            : 하위에 업무코드별 패키지 생성 
│   │                       └─ msg           : (ex: 전문관리 패키지 생성) 
│   │                          └─ controller : 콘트롤러 패키지 생성
│   │                          └─ service    : 서비스 패키지 생성
│   │                          └─ reposotory : 데이타베이스 접근 패키지 생성
│   │                          └─ model      : DTO(VO) 패키지 생성
```

