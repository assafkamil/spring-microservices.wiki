The microservice controller implements the Feign-Controller interface.

```java
@RestController
public class MainController implements Users {

    @Autowired
    private UserService userService;

    public List<UserResponse> allUsers() {
        return userService.getUsers().stream()
                .map(user -> new UserResponse(user.getUserId(), user.getUsername()))
                .collect(Collectors.toList());
    }
    public UserResponse newUser(@RequestBody UserRequest user) {
        User userReturn = userService.newUser(user.getUserId(), user.getUsername());
        return new UserResponse(userReturn.getUserId(), userReturn.getUsername());
    }
    public UserResponse getUser(@PathVariable Long userId) throws UserNotFoundException {
        User user = userService.getUser(userId);
        return new UserResponse(user.getUserId(), user.getUsername());
    }
}
```

Note that the controller methods inherit the @RequestMapping from the Feign-Controller interface.
The only exception is the controller method parameters, which require the mapping annotations as set on the Feign-Controller interface methods