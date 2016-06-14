The SDK, implemented using **Feign**, should have the same interface as the microservice controller.
Within the SDK project create an interface containing the @RequestMapping routes

```java
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;

import java.util.List;

public interface Users {
    @RequestMapping("/user")
    List<UserResponse> allUsers();

    @RequestMapping(value = "/user", method = RequestMethod.POST)
    UserResponse newUser(@RequestBody UserRequest user);

    @RequestMapping(value = "/user/{userId}", method = RequestMethod.GET)
    UserResponse getUser(@PathVariable Long userId) throws UserNotFoundException;
}
```