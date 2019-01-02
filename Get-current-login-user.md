You can always get the current login user by calling userService.getCurrentLoginUser();
You will need to 
```java
@Autowired
UserService userService;
```

Then 

```java
User user = userService.getCurrentLoginUser();
```