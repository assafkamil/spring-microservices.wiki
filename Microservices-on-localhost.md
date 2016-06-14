Running multiple microservices on localhost without **Discovery service** requires special configuration.

First, ensure each microservice runs on a different port. Configure the microservice port in **application.yml**
```yml
server:
  port: 8070
```

For each of the server microservices, configure the **application.yml** to point to the exact port where the server microservice resides

```yml
users:
  ribbon:
    listOfServers: http://localhost:8090
```
The above configuration refers to a microservice which is a client of the **users** microservice, assuming the users microservice runs on port 8090