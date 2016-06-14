Create SDK submodule with the name _[microservice-name]_-sdk.
For example, for microservice named **users** create the **users-sdk**.

Within the SDK project create a package on the name **_com.sample.[microservice-name]_.sdk**

Use the same Gradle template used for microservices.

Add the sdk project as a local dependency for the microservice.
It is required since the microservice project uses the classes and interfaces of the SDK for its controllers

```gradle
dependencies {
    compile("org.springframework.boot:spring-boot-starter-web")
    compile("org.springframework.cloud:spring-cloud-starter-feign")
    compile("org.springframework.cloud:spring-cloud-starter-ribbon")

    compile project(":users-sdk")
}
```