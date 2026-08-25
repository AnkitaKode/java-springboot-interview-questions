# 100 Spring Boot Interview Questions & Answers


> A clean, interview-focused collection of **100 Spring Boot questions and answers**, organized into **Basic, Medium, and Advanced** levels.

##  Guide

| Level | Questions | Focus |
|---|---:|---|
| Basic | 1–40 | Spring Boot fundamentals, annotations, REST, configuration, JPA, validation, testing |
| Medium | 41–70 | Boot internals, JPA/Hibernate, transactions, security, API design, caching, resilience |
| Advanced | 71–100 | Production scenarios, microservices, distributed systems, messaging, performance, observability |



---
## Table of Contents

| No. | Questions |
|---:|---|
| | ** Basic Questions** |
| 1 | [What is Spring Boot?](#1-what-is-spring-boot) |
| 2 | [What is the difference between Spring and Spring Boot?](#2-what-is-the-difference-between-spring-and-spring-boot) |
| 3 | [What are the main features of Spring Boot?](#3-what-are-the-main-features-of-spring-boot) |
| 4 | [What is `@SpringBootApplication`?](#4-what-is-springbootapplication) |
| 5 | [What does `@EnableAutoConfiguration` do?](#5-what-does-enableautoconfiguration-do) |
| 6 | [What is Spring Boot Auto-Configuration?](#6-what-is-spring-boot-auto-configuration) |
| 7 | [What are Spring Boot Starter dependencies?](#7-what-are-spring-boot-starter-dependencies) |
| 8 | [What is an embedded server in Spring Boot?](#8-what-is-an-embedded-server-in-spring-boot) |
| 9 | [How do you change the default port of a Spring Boot application?](#9-how-do-you-change-the-default-port-of-a-spring-boot-application) |
| 10 | [What is Dependency Injection?](#10-what-is-dependency-injection) |
| 11 | [What is a Spring Bean?](#11-what-is-a-spring-bean) |
| 12 | [What is `@Component`?](#12-what-is-component) |
| 13 | [Difference between `@Component`, `@Service`, `@Repository`, and `@Controller`?](#13-difference-between-component-service-repository-and-controller) |
| 14 | [What is `@Autowired`?](#14-what-is-autowired) |
| 15 | [Why is constructor injection preferred?](#15-why-is-constructor-injection-preferred) |
| 16 | [What is IoC?](#16-what-is-ioc) |
| 17 | [What is `@RestController`?](#17-what-is-restcontroller) |
| 18 | [Difference between `@Controller` and `@RestController`?](#18-difference-between-controller-and-restcontroller) |
| 19 | [What is `@RequestMapping`?](#19-what-is-requestmapping) |
| 20 | [Difference between `@PathVariable` and `@RequestParam`?](#20-difference-between-pathvariable-and-requestparam) |
| 21 | [What is `@RequestBody`?](#21-what-is-requestbody) |
| 22 | [Explain the flow of a REST API request in Spring Boot.](#22-explain-the-flow-of-a-rest-api-request-in-spring-boot) |
| 23 | [Why do we use Service and Repository layers?](#23-why-do-we-use-service-and-repository-layers) |
| 24 | [What is `application.properties`?](#24-what-is-applicationproperties) |
| 25 | [What is `application.yml`?](#25-what-is-applicationyml) |
| 26 | [What are Spring Profiles?](#26-what-are-spring-profiles) |
| 27 | [How do you read a property value in a Spring Boot application?](#27-how-do-you-read-a-property-value-in-a-spring-boot-application) |
| 28 | [What is Spring Data JPA?](#28-what-is-spring-data-jpa) |
| 29 | [Difference between JPA and Hibernate?](#29-difference-between-jpa-and-hibernate) |
| 30 | [What is `@Entity`?](#30-what-is-entity) |
| 31 | [What is `JpaRepository`?](#31-what-is-jparepository) |
| 32 | [How do you create a custom query in Spring Data JPA?](#32-how-do-you-create-a-custom-query-in-spring-data-jpa) |
| 33 | [How do you handle exceptions globally in Spring Boot?](#33-how-do-you-handle-exceptions-globally-in-spring-boot) |
| 34 | [What is `ResponseEntity`?](#34-what-is-responseentity) |
| 35 | [How do you validate request data in Spring Boot?](#35-how-do-you-validate-request-data-in-spring-boot) |
| 36 | [How do you test a Spring Boot application?](#36-how-do-you-test-a-spring-boot-application) |
| 37 | [Difference between unit testing and integration testing?](#37-difference-between-unit-testing-and-integration-testing) |
| 38 | [What is Spring Boot Actuator?](#38-what-is-spring-boot-actuator) |
| 39 | [Your Spring Boot API is returning 500 Internal Server Error. How would you debug it?](#39-your-spring-boot-api-is-returning-500-internal-server-error-how-would-you-debug-it) |
| 40 | [Explain a typical Spring Boot project architecture.](#40-explain-a-typical-spring-boot-project-architecture) |
| | ** Medium Questions** |
| 41 | [How does Spring Boot auto-configuration work internally?](#41-how-does-spring-boot-auto-configuration-work-internally) |
| 42 | [What happens when a Spring Boot application starts?](#42-what-happens-when-a-spring-boot-application-starts) |
| 43 | [What is the difference between `@Bean` and `@Component`?](#43-what-is-the-difference-between-bean-and-component) |
| 44 | [What happens if two beans of the same type are available?](#44-what-happens-if-two-beans-of-the-same-type-are-available) |
| 45 | [What are Spring Bean scopes?](#45-what-are-spring-bean-scopes) |
| 46 | [What is the N+1 query problem?](#46-what-is-the-n1-query-problem) |
| 47 | [What is the difference between Lazy and Eager loading?](#47-what-is-the-difference-between-lazy-and-eager-loading) |
| 48 | [What is the difference between `save()` and `saveAndFlush()`?](#48-what-is-the-difference-between-save-and-saveandflush) |
| 49 | [What is the persistence context in JPA?](#49-what-is-the-persistence-context-in-jpa) |
| 50 | [What is dirty checking in Hibernate?](#50-what-is-dirty-checking-in-hibernate) |
| 51 | [How does `@Transactional` work?](#51-how-does-transactional-work) |
| 52 | [What is the self-invocation problem with `@Transactional`?](#52-what-is-the-self-invocation-problem-with-transactional) |
| 53 | [Explain transaction propagation.](#53-explain-transaction-propagation) |
| 54 | [What is transaction isolation?](#54-what-is-transaction-isolation) |
| 55 | [What happens if an exception occurs inside a `@Transactional` method?](#55-what-happens-if-an-exception-occurs-inside-a-transactional-method) |
| 56 | [Explain the JWT authentication flow in Spring Boot.](#56-explain-the-jwt-authentication-flow-in-spring-boot) |
| 57 | [What is the difference between authentication and authorization?](#57-what-is-the-difference-between-authentication-and-authorization) |
| 58 | [How would you secure a REST API in production?](#58-how-would-you-secure-a-rest-api-in-production) |
| 59 | [How would you design a scalable REST API?](#59-how-would-you-design-a-scalable-rest-api) |
| 60 | [Why should we use DTOs instead of exposing JPA entities directly?](#60-why-should-we-use-dtos-instead-of-exposing-jpa-entities-directly) |
| 61 | [How does caching work in Spring Boot?](#61-how-does-caching-work-in-spring-boot) |
| 62 | [When should you NOT use caching?](#62-when-should-you-not-use-caching) |
| 63 | [Your Spring Boot API is slow. How would you investigate it?](#63-your-spring-boot-api-is-slow-how-would-you-investigate-it) |
| 64 | [How do Spring Boot microservices communicate with each other?](#64-how-do-spring-boot-microservices-communicate-with-each-other) |
| 65 | [What happens if one microservice is down?](#65-what-happens-if-one-microservice-is-down) |
| 66 | [What is a Circuit Breaker?](#66-what-is-a-circuit-breaker) |
| 67 | [How would you handle distributed transactions in microservices?](#67-how-would-you-handle-distributed-transactions-in-microservices) |
| 68 | [How would you prevent duplicate payment/order processing?](#68-how-would-you-prevent-duplicate-paymentorder-processing) |
| 69 | [When would you use Kafka instead of REST?](#69-when-would-you-use-kafka-instead-of-rest) |
| 70 | [How would you monitor a Spring Boot application in production?](#70-how-would-you-monitor-a-spring-boot-application-in-production) |
| | ** Advanced Questions** |
| 71 | [What is a Spring proxy and why is it important?](#71-what-is-a-spring-proxy-and-why-is-it-important) |
| 72 | [Why can `@Transactional` fail on self-invocation?](#72-why-can-transactional-fail-on-self-invocation) |
| 73 | [What is optimistic locking in JPA?](#73-what-is-optimistic-locking-in-jpa) |
| 74 | [What is pessimistic locking in JPA?](#74-what-is-pessimistic-locking-in-jpa) |
| 75 | [What is an entity graph in JPA?](#75-what-is-an-entity-graph-in-jpa) |
| 76 | [How would you prevent duplicate payment processing?](#76-how-would-you-prevent-duplicate-payment-processing) |
| 77 | [What is idempotency in a REST API?](#77-what-is-idempotency-in-a-rest-api) |
| 78 | [What is graceful degradation?](#78-what-is-graceful-degradation) |
| 79 | [What is bulkhead isolation?](#79-what-is-bulkhead-isolation) |
| 80 | [What is retry with exponential backoff?](#80-what-is-retry-with-exponential-backoff) |
| 81 | [What is distributed tracing?](#81-what-is-distributed-tracing) |
| 82 | [How would you design observability for a Spring Boot service?](#82-how-would-you-design-observability-for-a-spring-boot-service) |
| 83 | [How would you investigate a database bottleneck?](#83-how-would-you-investigate-a-database-bottleneck) |
| 84 | [How would you handle a downstream service that becomes slow?](#84-how-would-you-handle-a-downstream-service-that-becomes-slow) |
| 85 | [How do you prevent a cache from serving stale data?](#85-how-do-you-prevent-a-cache-from-serving-stale-data) |
| 86 | [How would you design a resilient order-processing flow?](#86-how-would-you-design-a-resilient-order-processing-flow) |
| 87 | [What is a dead-letter queue?](#87-what-is-a-dead-letter-queue) |
| 88 | [What is the difference between at-most-once and at-least-once delivery?](#88-what-is-the-difference-between-at-most-once-and-at-least-once-delivery) |
| 89 | [How do you make a Kafka consumer idempotent?](#89-how-do-you-make-a-kafka-consumer-idempotent) |
| 90 | [How would you handle a failed message in an event-driven system?](#90-how-would-you-handle-a-failed-message-in-an-event-driven-system) |
| 91 | [How would you secure internal microservice communication?](#91-how-would-you-secure-internal-microservice-communication) |
| 92 | [How would you handle configuration secrets in production?](#92-how-would-you-handle-configuration-secrets-in-production) |
| 93 | [How would you investigate high CPU usage in a Spring Boot application?](#93-how-would-you-investigate-high-cpu-usage-in-a-spring-boot-application) |
| 94 | [How would you investigate high memory usage?](#94-how-would-you-investigate-high-memory-usage) |
| 95 | [What is connection pool exhaustion?](#95-what-is-connection-pool-exhaustion) |
| 96 | [How would you design API versioning?](#96-how-would-you-design-api-versioning) |
| 97 | [How would you handle rate limiting?](#97-how-would-you-handle-rate-limiting) |
| 98 | [How would you prevent sensitive data from being exposed through APIs?](#98-how-would-you-prevent-sensitive-data-from-being-exposed-through-apis) |
| 99 | [How would you handle a distributed transaction without two-phase commit?](#99-how-would-you-handle-a-distributed-transaction-without-two-phase-commit) |
| 100 | [What production metrics would you monitor for a Spring Boot API?](#100-what-production-metrics-would-you-monitor-for-a-spring-boot-api) |
---


## Basic — 1–40

### 1. What is Spring Boot?

**Answer:**

Spring Boot is a framework built on top of the Spring Framework that makes it easier to develop standalone and production-ready Java applications.

It reduces configuration using **auto-configuration**, provides **starter dependencies**, supports **embedded servers**, and provides production features through **Spring Boot Actuator**.

**Interview line:**

> "Spring Boot simplifies Spring application development by reducing boilerplate configuration and providing production-ready defaults."
[⬆️ Back to Contents](#table-of-contents)

### 2. What is the difference between Spring and Spring Boot?

**Answer:**

Spring is the core framework that provides features such as Dependency Injection, IoC, AOP, MVC, and transaction management.

Spring Boot is built on Spring and simplifies configuration and application setup.

| **SpringSpring Boot**                   |                      |
| --------------------------------------- | -------------------- |
| More configuration                      | Less configuration   |
| No automatic embedded server by default | Embedded server      |
| Dependencies configured manually        | Starter dependencies |
| More setup required                     | Faster development   |
| Configuration is more explicit          | Auto-configuration   |

**Interview line:**

> "Spring provides the framework features, while Spring Boot simplifies configuring and running Spring applications."






[⬆️ Back to Contents](#table-of-contents)

### 3. What are the main features of Spring Boot?

**Answer:**

The major features are:

- Auto-configuration
- Starter dependencies
- Embedded servers
- Production-ready Actuator
- Externalized configuration
- Easy REST API development
- Minimal XML configuration






[⬆️ Back to Contents](#table-of-contents)

### 4. What is `@SpringBootApplication`?

**Answer:**

**`@SpringBootApplication`** is the main annotation used in a Spring Boot application.

It combines three annotations:

```
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan
```

So instead of writing all three separately, we normally use:

```
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```






[⬆️ Back to Contents](#table-of-contents)

### 5. What does `@EnableAutoConfiguration` do?

**Answer:**

It tells Spring Boot to automatically configure the application based on the dependencies available in the classpath.

For example, if Spring MVC dependencies are present, Spring Boot can automatically configure components required for a web application.

**Simple interview answer:**

> "It reduces manual configuration by automatically configuring beans based on the application's classpath and configuration."






[⬆️ Back to Contents](#table-of-contents)

### 6. What is Spring Boot Auto-Configuration?

**Answer:**

Auto-configuration automatically configures Spring components based on the application's dependencies and existing configuration.

For example, when we add the web starter, Spring Boot can configure Spring MVC and an embedded server.

It follows a **convention-over-configuration** approach.






[⬆️ Back to Contents](#table-of-contents)

### 7. What are Spring Boot Starter dependencies?

**Answer:**

Starters are predefined dependency bundles that provide everything required for a particular functionality.

For example:

```
spring-boot-starter-web
```

provides dependencies commonly required for building web and REST applications.

Other examples:

```
spring-boot-starter-data-jpa
spring-boot-starter-security
spring-boot-starter-test
```

**Why useful?**

They avoid manually adding many individual dependencies.






[⬆️ Back to Contents](#table-of-contents)

### 8. What is an embedded server in Spring Boot?

**Answer:**

Spring Boot can package an application together with an embedded web server.

Common servers include:

- Tomcat
- Jetty
- Undertow

For example, Spring Boot applications using the web starter commonly run with embedded Tomcat.

This allows us to run the application directly as a JAR:

```
java -jar application.jar
```






[⬆️ Back to Contents](#table-of-contents)

### 9. How do you change the default port of a Spring Boot application?

**Answer:**

In **`application.properties`**:

```
server.port=8081
```

The default HTTP port is typically **8080**.






[⬆️ Back to Contents](#table-of-contents)

### 10. What is Dependency Injection?

**Answer:**

Dependency Injection means that an object receives its required dependencies from the Spring container instead of creating them manually.

Without DI:

```
Service service = new Service();
```

With Spring:

```
@Service
public class UserService {
}
```

Spring creates and manages the object.

**Interview line:**

> "Dependency Injection reduces tight coupling and makes applications easier to test and maintain."




[⬆️ Back to Contents](#table-of-contents)

# Spring Beans & Annotations





### 11. What is a Spring Bean?

**Answer:**

A Spring Bean is an object that is created, managed, and maintained by the Spring IoC container.

For example:

```
@Service
public class UserService {
}
```

Spring detects the class and creates a bean for it.






[⬆️ Back to Contents](#table-of-contents)

### 12. What is `@Component`?

**Answer:**

**`@Component`** tells Spring that a class should be managed as a Spring Bean.

Example:

```
@Component
public class EmailService {
}
```

Spring automatically detects it through component scanning.






[⬆️ Back to Contents](#table-of-contents)

### 13. Difference between `@Component`, `@Service`, `@Repository`, and `@Controller`?

**Answer:**

All are Spring stereotypes, but they represent different layers.

```
@Component  → General component
@Service    → Business/service layer
@Repository → Database/persistence layer
@Controller → Web/MVC layer
```

For example:

```
@Service
public class UserService {
}
```

The important point is that **`@Service`** is more descriptive for the service layer.






[⬆️ Back to Contents](#table-of-contents)

### 14. What is `@Autowired`?

**Answer:**

**`@Autowired`** tells Spring to inject a dependency automatically.

Example:

```
@Service
public class UserService {

    private final UserRepository repository;

    @Autowired
    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

In modern Spring, if there is only one constructor, **`@Autowired`** can usually be omitted.






[⬆️ Back to Contents](#table-of-contents)

### 15. Why is constructor injection preferred?

**Answer:**

Constructor injection makes dependencies explicit and allows required dependencies to be **`final`**.

Example:

```
@Service
public class UserService {

    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

Advantages:

- Better testability
- Dependencies are explicit
- Supports immutable fields
- Avoids hidden dependencies

**Good interview answer:**

> "I prefer constructor injection because it makes dependencies explicit and makes unit testing easier."






[⬆️ Back to Contents](#table-of-contents)

### 16. What is IoC?

**Answer:**

IoC stands for **Inversion of Control**.

Normally, our application controls object creation.

With Spring, the Spring container controls object creation and dependency management.

So instead of:

```
UserService service = new UserService();
```

Spring manages the object.




[⬆️ Back to Contents](#table-of-contents)

# REST API / Spring MVC





### 17. What is `@RestController`?

**Answer:**

**`@RestController`** is used to create REST APIs.

It is effectively:

```
@Controller
@ResponseBody
```

It means the return value of a controller method is normally written directly to the HTTP response body, usually as JSON.

Example:

```
@RestController
@RequestMapping("/users")
public class UserController {

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.getUser(id);
    }
}
```






[⬆️ Back to Contents](#table-of-contents)

### 18. Difference between `@Controller` and `@RestController`?

**Answer:**

**`@Controller`** is commonly used for MVC applications that return views.

**`@RestController`** is used for REST APIs where methods normally return data such as JSON.

```
@Controller       → View/page
@RestController   → JSON/XML/API response
```






[⬆️ Back to Contents](#table-of-contents)

### 19. What is `@RequestMapping`?

**Answer:**

**`@RequestMapping`** maps HTTP requests to controller classes or methods.

Example:

```
@RequestMapping("/users")
```

We can also use specific annotations:

```
@GetMapping
@PostMapping
@PutMapping
@DeleteMapping
```






[⬆️ Back to Contents](#table-of-contents)

### 20. Difference between `@PathVariable` and `@RequestParam`?

**Answer:**

**`@PathVariable`** gets a value from the URL path.

```
/users/10

@GetMapping("/users/{id}")
public User getUser(@PathVariable Long id)
```

**`@RequestParam`** gets a query parameter.

```
/users?id=10

@GetMapping("/users")
public User getUser(@RequestParam Long id)
```

**Easy way to remember:**

```
PathVariable → /users/10
RequestParam → /users?id=10
```






[⬆️ Back to Contents](#table-of-contents)

### 21. What is `@RequestBody`?

**Answer:**

**`@RequestBody`** converts the HTTP request JSON body into a Java object.

For example:

```
{
    "name": "Ankita",
    "email": "ankita@example.com"
}
```

Controller:

```
@PostMapping("/users")
public User createUser(@RequestBody User user) {
    return userService.save(user);
}
```

Spring uses message converters, commonly Jackson for JSON, to perform the conversion.






[⬆️ Back to Contents](#table-of-contents)

### 22. Explain the flow of a REST API request in Spring Boot.

**Answer:**

A typical flow is:

```
Client
   ↓
Controller
   ↓
Service
   ↓
Repository
   ↓
Database
```

For example:

```
POST /users
      ↓
UserController
      ↓
UserService
      ↓
UserRepository
      ↓
MySQL
```

The controller handles the HTTP request, the service contains business logic, and the repository handles database operations.






[⬆️ Back to Contents](#table-of-contents)

### 23. Why do we use Service and Repository layers?

**Answer:**

We separate responsibilities.

```
Controller → HTTP/API logic
Service    → Business logic
Repository → Database logic
```

This improves:

- Maintainability
- Testability
- Separation of concerns
- Code organization




[⬆️ Back to Contents](#table-of-contents)

# Configuration





### 24. What is `application.properties`?

**Answer:**

It is used for external configuration of a Spring Boot application.

For example:

```
server.port=8081
spring.datasource.url=jdbc:mysql://localhost:3306/test
spring.datasource.username=root
```

It allows us to change configuration without changing Java source code.






[⬆️ Back to Contents](#table-of-contents)

### 25. What is `application.yml`?

**Answer:**

**`application.yml`** is another format for defining Spring Boot configuration.

For example:

```
server:
  port: 8081
```

Both **`.properties`** and **`.yml`** can be used for configuration.






[⬆️ Back to Contents](#table-of-contents)

### 26. What are Spring Profiles?

**Answer:**

Profiles allow us to maintain different configurations for different environments.

For example:

```
application-dev.properties
application-test.properties
application-prod.properties
```

We can activate one profile:

```
spring.profiles.active=dev
```

For example, development may use a local database while production uses a cloud database.






[⬆️ Back to Contents](#table-of-contents)

### 27. How do you read a property value in a Spring Boot application?

**Answer:**

One simple way is using **`@Value`**.

```
app.name=MyApplication
```

Then:

```
@Value("${app.name}")
private String appName;
```

For multiple related configuration properties, **`@ConfigurationProperties`** is generally cleaner.




[⬆️ Back to Contents](#table-of-contents)

# JPA / Database





### 28. What is Spring Data JPA?

**Answer:**

Spring Data JPA simplifies database access using JPA.

Instead of writing common CRUD implementations manually, we can create repository interfaces.

Example:

```
public interface UserRepository
        extends JpaRepository<User, Long> {
}
```

We automatically get methods such as:

```
findById()
findAll()
save()
deleteById()
```






[⬆️ Back to Contents](#table-of-contents)

### 29. Difference between JPA and Hibernate?

**Answer:**

JPA is a **specification** that defines how Java applications should interact with relational databases using ORM.

Hibernate is an **implementation of JPA**.

Simple way:

```
JPA       → Specification
Hibernate → Implementation
```






[⬆️ Back to Contents](#table-of-contents)

### 30. What is `@Entity`?

**Answer:**

**`@Entity`** tells JPA that a Java class should be mapped to a database table.

Example:

```
@Entity
public class User {

    @Id
    private Long id;

    private String name;
}
```

The class represents a database entity.






[⬆️ Back to Contents](#table-of-contents)

### 31. What is `JpaRepository`?

**Answer:**

**`JpaRepository`** is a Spring Data interface that provides ready-made database operations.

Example:

```
public interface UserRepository
        extends JpaRepository<User, Long> {
}
```

It provides operations such as:

```
save()
findById()
findAll()
delete()
count()
```

It also supports pagination and sorting.






[⬆️ Back to Contents](#table-of-contents)

### 32. How do you create a custom query in Spring Data JPA?

**Answer:**

We can use method-name queries.

```
List<User> findByName(String name);
```

Or use **`@Query`**:

```
@Query("SELECT u FROM User u WHERE u.email = :email")
User findByEmail(@Param("email") String email);
```




[⬆️ Back to Contents](#table-of-contents)

# Exception Handling





### 33. How do you handle exceptions globally in Spring Boot?

**Answer:**

We can use **`@ControllerAdvice`** with **`@ExceptionHandler`**.

Example:

```
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<String> handleUserNotFound(
            UserNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }
}
```

This prevents repeating exception-handling code in every controller.






[⬆️ Back to Contents](#table-of-contents)

### 34. What is `ResponseEntity`?

**Answer:**

**`ResponseEntity`** allows us to control the HTTP response.

We can specify:

- Status code
- Response body
- Headers

Example:

```
return ResponseEntity
        .status(HttpStatus.CREATED)
        .body(user);
```




[⬆️ Back to Contents](#table-of-contents)

# Validation





### 35. How do you validate request data in Spring Boot?

**Answer:**

We can use Bean Validation annotations such as:

```
@NotNull
@NotBlank
@Email
@Size
@Min
@Max
```

Example:

```
public class UserRequest {

    @NotBlank
    private String name;

    @Email
    private String email;
}
```

Then:

```
@PostMapping
public User create(@Valid @RequestBody UserRequest request) {
    ...
}
```

**`@Valid`** triggers validation.




[⬆️ Back to Contents](#table-of-contents)

# Testing





### 36. How do you test a Spring Boot application?

**Answer:**

Spring Boot applications can be tested using tools such as **JUnit, Mockito, and Spring Boot Test**.

For example:

```
@SpringBootTest
class UserServiceTest {
}
```

For controller testing, **`MockMvc`** is commonly used.

We can test:

- Service logic
- Controllers
- Repositories
- REST APIs
- Integration behavior






[⬆️ Back to Contents](#table-of-contents)

### 37. Difference between unit testing and integration testing?

**Answer:**

**Unit testing** tests a small piece of code in isolation.

Example:

```
UserService
```

using mocked dependencies.

**Integration testing** tests how multiple components work together.

Example:

```
Controller → Service → Repository → Database
```

**Interview line:**

> "Unit tests are fast and isolated, while integration tests verify that multiple components work correctly together."




[⬆️ Back to Contents](#table-of-contents)

# Actuator / Production





### 38. What is Spring Boot Actuator?

**Answer:**

Spring Boot Actuator provides endpoints for monitoring and managing an application.

It can provide information about:

- Health
- Metrics
- Application info
- Beans
- Environment

For example:

```
/actuator/health
```

can be used to check application health.




[⬆️ Back to Contents](#table-of-contents)

# Practical Interview Questions





### 39. Your Spring Boot API is returning 500 Internal Server Error. How would you debug it?

**Answer:**

I would follow these steps:

1. Check application logs and stack trace.
2. Identify which layer caused the exception.
3. Check the controller input.
4. Check service/business logic.
5. Check repository/database queries.
6. Verify database connectivity.
7. Check exception handling.
8. Reproduce the issue using Postman or another API client.
9. Add appropriate logging if required.

**Strong interview answer:**

> "I would first check the logs and stack trace rather than guessing. Then I would trace the request through controller, service, repository, and database to identify the exact failure point."






[⬆️ Back to Contents](#table-of-contents)

### 40. Explain a typical Spring Boot project architecture.

**Answer:**

For a REST-based application, I would generally structure it like:

```
src/main/java
    └── controller
    └── service
    └── repository
    └── entity
    └── dto
    └── exception
    └── config
```

The request flows like:

```
Client
   ↓
Controller
   ↓
Service
   ↓
Repository
   ↓
Database
```

For example, in a user-management application:

```
UserController
      ↓
UserService
      ↓
UserRepository
      ↓
MySQL/PostgreSQL
```

This keeps API handling, business logic, and database access separated.




[⬆️ Back to Contents](#table-of-contents)

---




## Medium — 41–70





### 41. How does Spring Boot auto-configuration work internally?

**Answer:**

Spring Boot uses **`@EnableAutoConfiguration`** to automatically configure beans based on the dependencies available on the classpath.

It uses conditional configuration such as:

```
@ConditionalOnClass
@ConditionalOnMissingBean
@ConditionalOnProperty
```

For example, if Spring MVC dependencies are present and a web application is detected, Spring Boot automatically configures the required MVC components.

**Interview answer:**

> "Auto-configuration examines the classpath and application properties and conditionally creates beans that are not already defined by the developer."

This is a frequently tested deeper Spring Boot concept.






[⬆️ Back to Contents](#table-of-contents)

### 42. What happens when a Spring Boot application starts?

**Answer:**

The basic startup flow is:

```
main()
   ↓
SpringApplication.run()
   ↓
Create ApplicationContext
   ↓
Read configuration
   ↓
Perform component scanning
   ↓
Apply auto-configuration
   ↓
Create and initialize beans
   ↓
Start embedded server
   ↓
Application ready
```

Spring creates the application context and initializes the beans before the application becomes ready to serve requests.






[⬆️ Back to Contents](#table-of-contents)

### 43. What is the difference between `@Bean` and `@Component`?

**Answer:**

**`@Component`** is placed on a class and allows component scanning to detect it.

```
@Component
public class EmailService {
}
```

**`@Bean`** is placed on a method inside a configuration class.

```
@Configuration
public class AppConfig {

    @Bean
    public EmailService emailService() {
        return new EmailService();
    }
}
```

Use **`@Bean`** when you need explicit control over object creation, especially for third-party classes.






[⬆️ Back to Contents](#table-of-contents)

### 44. What happens if two beans of the same type are available?

**Answer:**

Spring cannot determine which bean to inject and can throw **`NoUniqueBeanDefinitionException`**.

We can solve it using **`@Qualifier`**:

```
@Autowired
public PaymentService(
    @Qualifier("stripePayment") PaymentGateway gateway) {
}
```

Or mark one bean as the default using:

```
@Primary
```






[⬆️ Back to Contents](#table-of-contents)

### 45. What are Spring Bean scopes?

**Answer:**

Common scopes include:

- **`singleton`** — one bean instance per Spring container
- **`prototype`** — new instance whenever requested
- **`request`** — one instance per HTTP request
- **`session`** — one instance per HTTP session

The default scope is **singleton**.




[⬆️ Back to Contents](#table-of-contents)

# JPA & Hibernate — High Priority





### 46. What is the N+1 query problem?

**Answer:**

Suppose we retrieve 100 users:

```
SELECT * FROM users;
```

Then Hibernate executes another query for each user's orders:

```
1 query → users
100 queries → orders
```

So we have **101 queries**.

This is the N+1 problem.

Possible solutions include:

- Fetch join
- Entity graphs
- Batch fetching
- Carefully designed queries
- DTO projections

Example:

```
@Query("""
    SELECT u FROM User u
    JOIN FETCH u.orders
""")
List<User> findUsersWithOrders();
```

This is a particularly important JPA interview topic.






[⬆️ Back to Contents](#table-of-contents)

### 47. What is the difference between Lazy and Eager loading?

**Answer:**

**Lazy loading** loads the related entity only when it is accessed.

**Eager loading** loads it immediately.

For example:

```
@OneToMany(fetch = FetchType.LAZY)
private List<Order> orders;
```

Lazy loading is generally preferred for large relationships because loading everything eagerly can cause unnecessary database queries and memory usage.






[⬆️ Back to Contents](#table-of-contents)

### 48. What is the difference between `save()` and `saveAndFlush()`?

**Answer:**

**`save()`** persists the entity within the persistence context, but the SQL may not be executed immediately.

**`saveAndFlush()`** explicitly flushes the persistence context to the database.

```
repository.save(user);
```

versus:

```
repository.saveAndFlush(user);
```

**Important:** flushing does not necessarily mean committing the transaction.






[⬆️ Back to Contents](#table-of-contents)

### 49. What is the persistence context in JPA?

**Answer:**

The persistence context is a collection of managed entity objects maintained by the JPA provider.

It tracks entity changes.

For example:

```
User user = repository.findById(1L).get();

user.setName("Ankita");
```

If **`user`** is managed inside a transaction, Hibernate can detect the change and generate an **`UPDATE`** during flush/commit.

This is called **dirty checking**.






[⬆️ Back to Contents](#table-of-contents)

### 50. What is dirty checking in Hibernate?

**Answer:**

Dirty checking means Hibernate automatically detects changes made to managed entities.

Example:

```
@Transactional
public void updateUser(Long id) {

    User user = repository.findById(id).get();

    user.setName("New Name");
}
```

We don't necessarily need:

```
repository.save(user);
```

If the entity is managed, Hibernate detects the modification and generates an update when the persistence context is flushed.




[⬆️ Back to Contents](#table-of-contents)

# Transactions




### 51. How does `@Transactional` work?

**Answer:**

**`@Transactional`** defines a transaction boundary.

Example:

```
@Transactional
public void transferMoney() {

    debitAccount();

    creditAccount();
}
```

If an appropriate exception causes rollback, the transaction can be rolled back so that both operations don't leave the database in an inconsistent state.

Spring commonly implements this using **AOP proxies**.






[⬆️ Back to Contents](#table-of-contents)

### 52. What is the self-invocation problem with `@Transactional`?

**Answer:**

This is a common Spring interview trap.

Suppose:

```
@Service
public class PaymentService {

    public void process() {
        savePayment();
    }

    @Transactional
    public void savePayment() {
        // database operation
    }
}
```

Calling **`savePayment()`** from the same object does not pass through Spring's proxy.

Therefore, the transactional interceptor may not be applied.

**Interview line:**

> "**`@Transactional`** works through Spring's proxy mechanism, so self-invocation can bypass the proxy."

This is repeatedly highlighted as an important Spring interview gotcha.






[⬆️ Back to Contents](#table-of-contents)

### 53. Explain transaction propagation.

**Answer:**

Propagation defines what happens when a transactional method calls another transactional method.

Common propagation types:

```
REQUIRED
REQUIRES_NEW
SUPPORTS
MANDATORY
NESTED
NOT_SUPPORTED
NEVER
```

The most common is:

```
@Transactional(propagation = Propagation.REQUIRED)
```

It means:

> Join the existing transaction if one exists; otherwise create a new transaction.






[⬆️ Back to Contents](#table-of-contents)

### 54. What is transaction isolation?

**Answer:**

Isolation determines how one transaction can see changes made by other transactions.

Common levels:

```
READ_UNCOMMITTED
READ_COMMITTED
REPEATABLE_READ
SERIALIZABLE
```

Higher isolation generally provides stronger consistency but can reduce concurrency.






[⬆️ Back to Contents](#table-of-contents)

### 55. What happens if an exception occurs inside a `@Transactional` method?

**Answer:**

Spring's rollback behavior depends on the exception type and configuration.

By default, Spring generally rolls back for **unchecked exceptions** such as:

```
RuntimeException
```

For checked exceptions, we can explicitly configure:

```
@Transactional(rollbackFor = Exception.class)
```




[⬆️ Back to Contents](#table-of-contents)

# Spring Security





### 56. Explain the JWT authentication flow in Spring Boot.

**Answer:**

A typical flow is:

```
Login request
     ↓
Authentication
     ↓
Validate username/password
     ↓
Generate JWT
     ↓
Client stores token
     ↓
Client sends JWT with requests
     ↓
JWT Filter validates token
     ↓
SecurityContext
     ↓
Controller
```

The JWT usually contains claims such as user identity and expiration.

The server validates the signature and token validity before allowing access.

JWT-based stateless authentication is a common Spring Boot interview topic.






[⬆️ Back to Contents](#table-of-contents)

### 57. What is the difference between authentication and authorization?

**Answer:**

**Authentication** answers:

> Who are you?

Example: username/password or JWT.

**Authorization** answers:

> What are you allowed to access?

Example:

```
ADMIN → DELETE users
USER  → VIEW users
```






[⬆️ Back to Contents](#table-of-contents)

### 58. How would you secure a REST API in production?

**Answer:**

I would consider:

- Spring Security
- JWT or OAuth 2.0
- Password hashing using BCrypt/Argon2
- Role/authority-based authorization
- HTTPS
- Input validation
- Rate limiting
- Secure CORS configuration
- Proper error handling
- Avoid exposing sensitive Actuator endpoints

The important point is to explain **why** each layer is needed rather than simply saying "use JWT."




[⬆️ Back to Contents](#table-of-contents)

# REST & API Design





### 59. How would you design a scalable REST API?

**Answer:**

I would consider:

- Stateless API design
- Pagination
- Filtering and sorting
- Proper HTTP status codes
- DTOs
- Validation
- Global exception handling
- Authentication/authorization
- API versioning
- Caching where appropriate
- Rate limiting
- Logging and monitoring

For example:

```
GET /api/v1/products?page=0&size=20
```

rather than returning millions of records at once.






[⬆️ Back to Contents](#table-of-contents)

### 60. Why should we use DTOs instead of exposing JPA entities directly?

**Answer:**

DTOs separate the API model from the database model.

Benefits:

- Prevent exposing internal fields
- Control API response structure
- Avoid accidentally exposing sensitive data
- Reduce coupling
- Make API evolution easier
- Help prevent serialization problems with entity relationships

Example:

```
public class UserResponse {
    private Long id;
    private String name;
}
```

instead of directly returning the complete **`User`** entity.




[⬆️ Back to Contents](#table-of-contents)

# Caching & Performance





### 61. How does caching work in Spring Boot?

**Answer:**

Spring provides caching abstractions such as:

```
@Cacheable
@CachePut
@CacheEvict
```

Example:

```
@Cacheable("users")
public User getUser(Long id) {
    return repository.findById(id).orElseThrow();
}
```

The first request retrieves the user from the database.

Subsequent requests can retrieve it from the cache.

Redis is commonly used as a distributed cache.






[⬆️ Back to Contents](#table-of-contents)

### 62. When should you NOT use caching?

**Answer:**

Caching is not automatically beneficial.

I would avoid or carefully evaluate caching when:

- Data changes very frequently
- Strong real-time consistency is required
- Cache invalidation is difficult
- Data is rarely accessed
- Data is highly user-specific and difficult to manage safely

A good interview answer mentions the **cache invalidation problem**.






[⬆️ Back to Contents](#table-of-contents)

### 63. Your Spring Boot API is slow. How would you investigate it?

**Answer:**

I would not immediately increase server resources.

I would first measure where the latency comes from:

```
Client
 ↓
Controller
 ↓
Service
 ↓
Database
 ↓
External API
```

I would check:

- Application metrics
- Logs
- Database query execution time
- Slow SQL queries
- N+1 queries
- Connection pool
- External API latency
- CPU and memory
- Thread usage
- Cache hit rate

Then optimize the actual bottleneck.

Production-oriented interviewers increasingly focus on this kind of troubleshooting rather than theoretical definitions. 




[⬆️ Back to Contents](#table-of-contents)

# Microservices





### 64. How do Spring Boot microservices communicate with each other?

**Answer:**

Two common approaches are:

**Synchronous:**

```
Service A → HTTP → Service B
```

using technologies such as **`RestClient`**, **`WebClient`**, or declarative clients.

**Asynchronous:**

```
Service A → Kafka → Service B
```

Asynchronous communication is useful when immediate responses aren't required and we want to decouple services.

Current interview material commonly compares synchronous clients and messaging approaches.






[⬆️ Back to Contents](#table-of-contents)

### 65. What happens if one microservice is down?

**Answer:**

Without protection, failures can propagate:

```
A → B → C
```

If C fails, B becomes slow or fails, which can affect A.

I would use resilience patterns such as:

- Timeout
- Retry with backoff
- Circuit breaker
- Fallback
- Bulkhead
- Rate limiting

For example:

```
Service A
   ↓
Circuit Breaker
   ↓
Service B
```






[⬆️ Back to Contents](#table-of-contents)

### 66. What is a Circuit Breaker?

**Answer:**

A circuit breaker prevents repeated calls to an unhealthy service.

It generally has states:

```
CLOSED
   ↓
OPEN
   ↓
HALF_OPEN
```

When failures cross a threshold, the circuit opens and requests fail fast instead of continuously calling the failing service.

**Why useful?**

It prevents cascading failures.

Circuit breakers and resilience are repeatedly included in current Spring Boot interview material.






[⬆️ Back to Contents](#table-of-contents)

### 67. How would you handle distributed transactions in microservices?

**Answer:**

A normal database transaction cannot easily span independent databases belonging to multiple services.

Instead, we can use patterns such as **Saga**.

Example:

```
Order Service
     ↓
Payment Service
     ↓
Inventory Service
```

If inventory fails after payment succeeds, a compensating action can be triggered to refund the payment.

Two common Saga approaches are:

- Choreography
- Orchestration






[⬆️ Back to Contents](#table-of-contents)

### 68. How would you prevent duplicate payment/order processing?

**Answer:**

I would make the API **idempotent**.

For example, the client sends:

```
Idempotency-Key: abc123
```

The server stores the result associated with that key.

If the same request arrives again, the server returns the existing result instead of processing the payment again.

This is particularly important for payment APIs and distributed systems.




[⬆️ Back to Contents](#table-of-contents)

# Messaging / Async





### 69. When would you use Kafka instead of REST?

**Answer:**

I would use REST when the caller needs an immediate response.

For example:

```
GET /users/10
```

Kafka is more appropriate when we want asynchronous event-driven communication.

Example:

```
Order Created
     ↓
Kafka
 ┌───┼────┐
 ↓   ↓    ↓
Email Payment Inventory
```

Advantages include:

- Decoupling
- Asynchronous processing
- Event-driven architecture
- High throughput
- Ability to replay events

Kafka integration is now a common advanced Spring Boot interview area.






[⬆️ Back to Contents](#table-of-contents)

### 70. How would you monitor a Spring Boot application in production?

**Answer:**

I would implement observability using:

```
Logs
Metrics
Traces
```

Spring Boot Actuator can expose health and metrics information.

For a larger production system, I might use:

```
Spring Boot Actuator
       ↓
Micrometer
       ↓
Prometheus
       ↓
Grafana
```

For distributed tracing, OpenTelemetry-based tooling can help trace a request across services.

I would monitor:

- Request latency
- Error rate
- Throughput
- CPU
- Memory
- Database performance
- JVM metrics
- External service failures

Production interviewers increasingly ask about observability, graceful operation, configuration, and performance—not just coding Spring controllers. 




[⬆️ Back to Contents](#table-of-contents)

## 🔥 Highest-Priority 15 for Your Preparation

For a **Java Backend / Spring Boot fresher-to-junior interview**, I'd prioritize these first:

1. Auto-configuration internals
2. Spring Boot startup flow
3. **`@Bean`** vs **`@Component`**
4. Bean ambiguity — **`@Qualifier`** vs **`@Primary`**
5. N+1 problem
6. Lazy vs Eager loading
7. Persistence Context + Dirty Checking
8. **`@Transactional`**
9. Transaction propagation
10. Transaction isolation
11. Self-invocation problem
12. JWT authentication flow
13. DTO vs Entity
14. Circuit Breaker
15. Idempotency + duplicate request handling

These are much closer to the **"I know how Spring Boot actually works"** level than simply memorizing annotations. Current 2026 interview sources particularly emphasize transactions, JPA behavior, proxies, security, resilience, performance, and production troubleshooting.



---




## Advanced — 71–100





### 71. What is a Spring proxy and why is it important?

**Answer:**

A Spring proxy wraps a target bean to apply cross-cutting behavior such as transactions, security, and caching.






[⬆️ Back to Contents](#table-of-contents)

### 72. Why can `@Transactional` fail on self-invocation?

**Answer:**

Spring commonly applies transactions through proxies. A method calling another method on the same object can bypass that proxy, so the transactional interceptor may not run.






[⬆️ Back to Contents](#table-of-contents)

### 73. What is optimistic locking in JPA?

**Answer:**

Optimistic locking detects conflicting updates, commonly with `@Version`, so one transaction does not silently overwrite another transaction's changes.






[⬆️ Back to Contents](#table-of-contents)

### 74. What is pessimistic locking in JPA?

**Answer:**

Pessimistic locking obtains a database lock while data is being accessed or changed. It can protect critical updates but may reduce concurrency.






[⬆️ Back to Contents](#table-of-contents)

### 75. What is an entity graph in JPA?

**Answer:**

An entity graph defines which relationships should be fetched for a particular operation, helping control fetch plans and avoid unnecessary queries.






[⬆️ Back to Contents](#table-of-contents)

### 76. How would you prevent duplicate payment processing?

**Answer:**

Use an idempotency key, persist the key with the processing result, and return the existing result when the same request is received again.






[⬆️ Back to Contents](#table-of-contents)

### 77. What is idempotency in a REST API?

**Answer:**

An idempotent operation produces the same intended final state when the same request is repeated. It is especially important for payment and order APIs.






[⬆️ Back to Contents](#table-of-contents)

### 78. What is graceful degradation?

**Answer:**

Graceful degradation keeps a service partially usable when a dependency fails, for example by returning cached or fallback data.






[⬆️ Back to Contents](#table-of-contents)

### 79. What is bulkhead isolation?

**Answer:**

Bulkhead isolation limits the resources available to one workload or dependency so a failure cannot consume all resources of the application.






[⬆️ Back to Contents](#table-of-contents)

### 80. What is retry with exponential backoff?

**Answer:**

It retries transient failures while increasing the delay between attempts, reducing load on an unhealthy dependency.






[⬆️ Back to Contents](#table-of-contents)

### 81. What is distributed tracing?

**Answer:**

Distributed tracing follows a request across multiple services using trace and span information, making cross-service latency and failures easier to diagnose.






[⬆️ Back to Contents](#table-of-contents)

### 82. How would you design observability for a Spring Boot service?

**Answer:**

Combine structured logs, metrics, health checks, traces, correlation or trace IDs, dashboards, and alerts for latency, errors, throughput, resources, and dependency failures.






[⬆️ Back to Contents](#table-of-contents)

### 83. How would you investigate a database bottleneck?

**Answer:**

Measure query latency, inspect SQL and execution plans, check indexes, connection-pool usage, N+1 queries, transaction scope, and database resource utilization.






[⬆️ Back to Contents](#table-of-contents)

### 84. How would you handle a downstream service that becomes slow?

**Answer:**

Set timeouts, use bounded retries with backoff where appropriate, add a circuit breaker, isolate resources, and provide a controlled fallback when possible.






[⬆️ Back to Contents](#table-of-contents)

### 85. How do you prevent a cache from serving stale data?

**Answer:**

Choose an appropriate TTL and invalidation strategy, update or evict cache entries after writes, and use versioning or event-based invalidation where needed.






[⬆️ Back to Contents](#table-of-contents)

### 86. How would you design a resilient order-processing flow?

**Answer:**

Use idempotency, clear transaction boundaries, reliable messaging, retries for transient failures, a dead-letter strategy, and compensating actions for distributed failures.






[⬆️ Back to Contents](#table-of-contents)

### 87. What is a dead-letter queue?

**Answer:**

A dead-letter queue stores messages that cannot be successfully processed after the configured retry or failure policy, allowing later inspection or reprocessing.






[⬆️ Back to Contents](#table-of-contents)

### 88. What is the difference between at-most-once and at-least-once delivery?

**Answer:**

At-most-once delivery may lose messages but avoids duplicates; at-least-once delivery retries messages and can produce duplicates, so consumers should often be idempotent.






[⬆️ Back to Contents](#table-of-contents)

### 89. How do you make a Kafka consumer idempotent?

**Answer:**

Use a unique event or business key, record processed state when needed, and make the consumer operation safe to execute more than once.






[⬆️ Back to Contents](#table-of-contents)

### 90. How would you handle a failed message in an event-driven system?

**Answer:**

Retry transient failures, route persistent failures to a dead-letter queue, log enough context for diagnosis, and provide a safe reprocessing mechanism.






[⬆️ Back to Contents](#table-of-contents)

### 91. How would you secure internal microservice communication?

**Answer:**

Use authenticated service-to-service communication, TLS, authorization policies, short-lived credentials or tokens, and least-privilege access.






[⬆️ Back to Contents](#table-of-contents)

### 92. How would you handle configuration secrets in production?

**Answer:**

Keep secrets outside source control, use a secret-management solution or secure environment configuration, restrict access, and rotate credentials.






[⬆️ Back to Contents](#table-of-contents)

### 93. How would you investigate high CPU usage in a Spring Boot application?

**Answer:**

Check metrics and thread activity, identify hot code paths, inspect garbage collection and request load, and profile the application before changing resource limits.






[⬆️ Back to Contents](#table-of-contents)

### 94. How would you investigate high memory usage?

**Answer:**

Check heap and non-heap metrics, garbage collection, object allocation, caches, thread counts, and heap dumps to identify retention or allocation problems.






[⬆️ Back to Contents](#table-of-contents)

### 95. What is connection pool exhaustion?

**Answer:**

It occurs when all database connections are busy or unavailable, causing requests to wait or fail. Investigate pool sizing, slow queries, transaction duration, and connection leaks.






[⬆️ Back to Contents](#table-of-contents)

### 96. How would you design API versioning?

**Answer:**

Use a consistent strategy such as URL or header versioning, keep backward compatibility where practical, and deprecate old versions with a clear migration path.






[⬆️ Back to Contents](#table-of-contents)

### 97. How would you handle rate limiting?

**Answer:**

Limit requests per client or identity using a suitable algorithm and shared store when needed, then return an appropriate response when the limit is exceeded.






[⬆️ Back to Contents](#table-of-contents)

### 98. How would you prevent sensitive data from being exposed through APIs?

**Answer:**

Use DTOs, explicit response fields, validation, authorization, secure serialization, and careful logging so secrets and internal fields are not returned.






[⬆️ Back to Contents](#table-of-contents)

### 99. How would you handle a distributed transaction without two-phase commit?

**Answer:**

Use a Saga-style workflow with local transactions and compensating actions, implemented through orchestration or choreography.






[⬆️ Back to Contents](#table-of-contents)

### 100. What production metrics would you monitor for a Spring Boot API?

**Answer:**

Track latency, throughput, error rate, CPU, memory, JVM metrics, database performance, connection pools, cache behavior, and downstream dependency failures.




[⬆️ Back to Contents](#table-of-contents)

---



---



## Interview Preparation Tips

- Understand the **why**, not only the definition.
- Practice answering each question in **30–60 seconds**.
- Be ready for follow-ups such as **How? Why? What happens internally? What if it fails?**
- For Java backend interviews, prioritize **DI/IoC, REST, JPA/Hibernate, transactions, security, caching, microservices, resilience, and observability**.
- Connect answers to your own Spring Boot projects whenever possible.

⭐ If this repository helps your preparation, consider giving it a star.

