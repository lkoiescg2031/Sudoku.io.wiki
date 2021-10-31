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

## db 설정 issue

### Q1. psql 명령 실행시 에러 발생
```
psql: error: connection to server on socket "/tmp/.s.PGSQL.5432" failed: No such file or directory
	Is the server running locally and accepting connections on that socket?
```

A1. [서버를 시작해줌](https://dba.stackexchange.com/questions/75214/postgresql-not-running-on-mac)
```
pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start
```

# logger 설정

[log4j2 설정](https://huisam.tistory.com/entry/log4j2)

[log4jdbclog4j2](https://rimkongs.tistory.com/312)

