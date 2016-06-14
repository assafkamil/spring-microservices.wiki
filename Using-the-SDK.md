Inject the SDK of a server microservice in the relevant service \ controller and call its methods as if it was a regular Spring Bean

```java
public class OrderService {
    
    @Autowired
    UsersSDK usersSDK;
    
    public void makeOrder(Long userId, String product) throws UserNotFoundException {
        UserResponse user = usersSDK.getUser(userId);
        
        //Make the order
    }
}
```