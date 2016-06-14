Microservice SDK is a utility Jar to be used by the microservice's clients.

Implementing SDK requires the following:

1. Create a Gradle module with the name [microservice-name]-sdk.
1. Define the POJOs for requests and responses to be used by the microservice controller and the SDK
1. Define interface to be used both by the SDK Feign and the microservice controller (Feign-Controller interface)
1. Create a **@FeignClient** interface which inherits from the Feign-Controller interface above
1. Implement the Feign-Controller interface by the microservice controller