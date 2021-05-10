This application was built based on the [udemy course](https://www.udemy.com/course/microservices-with-spring-boot-and-spring-cloud)

# Application progress

1. Create the app with simple endpoints to [add and create users](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/b1e2e25343c059ca6a43e185f3b935f1bb49d6f0).
2. [Custom Exception Handling](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/c64b62b2c6c07a734f1691e51750dc33e89c27e0).
3. Add a [DELETE endpoint](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/b76e018b54d7cc29ca6a7855f9120666c9f4da0f) to remove users.
4. Add [validation for request body](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/dab797fbd7ee3f135e91eda3855a166cb5f62b8c).
5. HATEOAS - adding link to other resources with API response, ex. [return a link to all users with get user](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/de89dffa4fd5898d5b106a5bed7f4f69e79c2206).
6. [Internationalization](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/660d81d8260e9727d3a4b01fda15db11640c00e2).
7. Rest assured testing [example](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/ee00a9fbe007aec0ca248af4397a49eb0194d77e), For more information look at [this](https://github.com/rest-assured/rest-assured/wiki/Usage#getting-response-data).
8. [Swagger2](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/9c2d597226c9a9afb32df4caea1a688c0f298f0b).
9. Enabling monitoring [ACTUATOR](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/db4d9a144dd1443d6b33c6e92927f735787ca627).
10. [Dynamic Filtering](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/0948d213a0eec9dd63932d0bd27f805fcf0c044e) - Choosing which fields to return in a JSON response.
11. [API Versioning](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/48ca72a281f4aaac9053c44f67268327f4be197e) - using different methods: URL, params, Accept header(produces) or custom headers.
12. [Basic Authentication](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/d0ef637e230a261b08d580274044ca56bffdd821) - using a username and password.
13. [JPA Repository](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/1c0a692c5d72173873e83ddfee7d7958d73a418c).
14. Extend the application to create and get posts for users - [add posts endpoints](https://github.com/hadeelabdallah/UsersOnBoardingApp/commit/522213ddac3b6b0818cd677b93a512f732eddb5f).

# Newly Learned Information

* **Setting the location uri in ResponseEntity**

```
@PostMapping("/users")
public ResponseEntity createUser(@RequestBody User user){
    User saved = userDaoService.save(user);
    URI location = ServletUriComponentsBuilder.fromCurrentRequestUri().path("/{id}").buildAndExpand(saved.getId()).toUri();
    return ResponseEntity.created(location).build();
}
```

* **ControllerAdvice** Annotation used when methods are shared across multiple controllers.

* **HATEOAS** - Add links to other endpoints with API responses.

```
import static org.springframework.hateoas.server.mvc.WebMvcLinkBuilder.*;

EntityModel<User> resource = EntityModel.of(user);
WebMvcLinkBuilder webMvcLinkBuilder = linkTo(methodOn(this.getClass()).retrieveAll());
resource.add(webMvcLinkBuilder.withRel("all-users"));
```
* **Internationalization**

Define a LocaleResolver Bean 
```
 @Bean
LocaleResolver localeResolver(){
    AcceptHeaderLocaleResolver localeResolver = new AcceptHeaderLocaleResolver();
    localeResolver.setDefaultLocale(Locale.US);
    return localeResolver;
}
```
Define where are the messages located in the properties file
```
spring.messages.basename=messages
```
Call the get message with the locale to get the translated string
```
resourceBundleMessageSource.getMessage("message.good.morning", null, LocaleContextHolder.getLocale());
```

