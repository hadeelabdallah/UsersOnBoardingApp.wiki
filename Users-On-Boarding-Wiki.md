This application was built based on the [udemy course](https://www.udemy.com/course/microservices-with-spring-boot-and-spring-cloud)

# Application progress

1. Create the app with simple endpoints to [add and create users](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/b1e2e25343c059ca6a43e185f3b935f1bb49d6f0).
2. [Custom Exception Handling](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/c64b62b2c6c07a734f1691e51750dc33e89c27e0).
3. Add a [DELETE endpoint](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/b76e018b54d7cc29ca6a7855f9120666c9f4da0f) to remove users.
4. Add [Validation for Request body](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/dab797fbd7ee3f135e91eda3855a166cb5f62b8c).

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

