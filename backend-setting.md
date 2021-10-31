# 개발 환경

java version 8

m1 mac bigsur

intellij   


# spring 설정
[spring initializr](https://start.spring.io/) 로 스프링 초기화
  - spring web, mybatis framework, lombok, postgre jdbc, ...

# db 설정

postgres mac 설치

```
brew install postgres
initdb /usr/local/var/postgres
brew services start postgresql
pg_ctl -D /usr/local/var/postgres -l logfile start
```

[postgres spring 연동](https://velog.io/@jwpark06/SpringBoot%EC%97%90-JDBC%EB%A1%9C-Postgresql-%EC%97%B0%EB%8F%99%ED%95%98%EA%B8%B0)

## psql connection error 시

서버를 시작해줌
```
pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start
```

# logger 설정

[loj4j2 설정](https://huisam.tistory.com/entry/log4j2)

