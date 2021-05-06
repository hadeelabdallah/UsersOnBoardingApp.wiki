This application was built based on the [udemy course](https://www.udemy.com/course/microservices-with-spring-boot-and-spring-cloud)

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

