The Feign client interface (the actual SDK) inherits from the Feign-Controller interface defined in the previous section

```java
import org.springframework.cloud.netflix.feign.FeignClient;

@FeignClient("users")
public interface UsersSDK extends Users {
}
```