HSQLDB persistent of spring boot 2.0.3 shuold be set in two files:

dependency by org.springframework.boot:spring-boot-starter-data-jpa in build.gradle

add url and spring.jpa.hibernate.ddl-auto as below:
spring.datasource.url = jdbc:hsqldb:file:./db/testdb
spring.datasource.username = SA
spring.datasource.password = 
spring.jpa.hibernate.ddl-auto = update