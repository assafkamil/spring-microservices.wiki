Configure the DB connection in main/resources/application.yml
```yml
spring:
  datasource:
    driverClassName: com.mysql.jdbc.Driver
    url: jdbc:mysql://localhost/vacations
    username: vacations
    password: 123456
```

For tests configure the H2 in test/resources/application.yml
```yml
spring:
  datasource:
    driverClassName: org.h2.Driver
    url: jdbc:h2:mem:test;MODE=PostgreSQL
```