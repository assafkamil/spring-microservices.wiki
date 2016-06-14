Most of the microservices act both as clients of other microservices and servers for others.

First, update the Gradle dependencies of the microservice to support its server microservices.
```gradle
dependencies {
    compile project(":users-sdk")
    compile project(":books-sdk")
}
```

Enabling the SDK of client microservices is done by annotating a **@Configuration** class with **@EnableFeignClient**

Since the microservice SDK is also a dependency of the microservice, it is advised to specify the exact packages of the server microservices' SDK - by that preventing the load of the microservice own SDK.

```java
@SpringBootApplication
@EnableConfigurationProperties
@EnableFeignClients(basePackages = {"com.sample.users.sdk", "com.sample.books.sdk"})
public class Application {
    public static void main(String args[]) {
        SpringApplication.run(Application.class, args);
    }
}
```