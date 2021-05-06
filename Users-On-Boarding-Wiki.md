This application was built based on the [udemy course](https://www.udemy.com/course/microservices-with-spring-boot-and-spring-cloud)

# Application progress

1. Create the app with simple endpoints to add and create users: [commit](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/b1e2e25343c059ca6a43e185f3b935f1bb49d6f0).

# Newly Learned Information

* Setting the location uri in ResponseEntity

```
@PostMapping("/users")
public ResponseEntity createUser(@RequestBody User user){
    User saved = userDaoService.save(user);
    URI location = ServletUriComponentsBuilder.fromCurrentRequestUri().path("/{id}").buildAndExpand(saved.getId()).toUri();
    return ResponseEntity.created(location).build();
}
```

* ControllerAdvice Annotation used when methods are shared across multiple controllers.

