Gradle structure for basic Spring-Cloud microservice with support for Ribbon and Feign

```gradle
group 'com.sample'
version '1.0.0'


buildscript {
    ext {
        springBootVersion = '1.3.5.RELEASE'
        springCloudVersion = 'Brixton.RELEASE'
        springGradleDepManagement = '0.5.3.RELEASE'
    }
    repositories {
        mavenCentral()
        maven {
            url "https://plugins.gradle.org/m2/"
        }
    }
    dependencies {
        classpath("org.springframework.boot:spring-boot-gradle-plugin:${springBootVersion}")
        classpath("io.spring.gradle:dependency-management-plugin:${springGradleDepManagement}")
        //Used by Flyway
        classpath 'mysql:mysql-connector-java:5.1.34'
    }
}

apply plugin: 'java'
apply plugin: 'maven'

apply plugin: 'spring-boot'
apply plugin: "io.spring.dependency-management"

//Allows setting system properties (such as profiles) on gradle bootRun
bootRun {
    systemProperties = System.properties
}

plugins {
    id "org.flywaydb.flyway" version "4.0.3"
}

flyway {
    driver = 'com.mysql.jdbc.Driver'
    url = 'jdbc:mysql://localhost:3306/vacations'
    user = 'vacations'
    password = '123456'
    schemas = ['vacations']
}

repositories {
    mavenCentral()
    maven { url "http://repo.spring.io/snapshot" }
    maven { url "http://repo.spring.io/milestone" }
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-starter-parent:${springCloudVersion}"
    }
}

dependencies {
    compile("org.springframework.boot:spring-boot-starter-web")
    compile("org.springframework.cloud:spring-cloud-starter-feign")
    compile("org.springframework.cloud:spring-cloud-starter-ribbon")
    compile("org.springframework.boot:spring-boot-starter-data-jpa")
    compile("mysql:mysql-connector-java")
    testCompile("com.h2database:h2")
    testCompile("org.flywaydb.flyway-test-extensions:flyway-dbunit-test:4.0")
}
```