# Spring basics interview questions


## Prepare these ten first

| No. | Question | Slides |
| --- | --- | --- |
| 4 | What is Inversion of Control? | 19–24 |
| 5 | What is Dependency Injection? | 13 |
| 8 | Constructor, setter or field injection: which do you prefer? | 15–17 |
| 9 | BeanFactory vs ApplicationContext | 24 |
| 12 | What bean scopes does Spring support? | 29–30 |
| 14 | Explain the bean lifecycle | 31 |
| 18 | @Component vs @Bean | 34 |
| 26 | How does a request flow through Spring MVC? | 11, 41–42 |
| 28 | @Controller vs @RestController | 47 |
| 31 | What does @SpringBootApplication do? | 45 |

## Spring fundamentals, IoC and DI

### 1. What is Spring, and why is it used?

Spring is an open-source Java framework for building enterprise applications. Its container creates and connects objects, so classes stay loosely coupled and easy to test. It also cuts boilerplate for web, data access and transactions. *(Slides 3, 9, 12)*

### 2. Why is Spring called lightweight and non-invasive?

It works with plain Java objects (POJOs). Your business classes normally do not have to extend a Spring class or implement a Spring interface. *(Slide 9)*

### 3. Does Spring replace servlets?

No. Spring MVC is built on the Servlet API, and its DispatcherServlet is itself an HTTP servlet. Spring takes over request mapping, parameter binding and object wiring, which you would otherwise write by hand. *(Slides 8, 12)*

### 4. What is Inversion of Control (IoC)?

IoC is a design principle: responsibility for creating, configuring and managing objects moves from your code to a container. Without IoC, `Car` calls `new Engine()`. With IoC, the Spring container creates the `Engine` and hands it to `Car`. *(Slides 19–24)*

### 5. What is Dependency Injection (DI)?

DI is a design pattern in which an object receives its dependencies from outside instead of creating them. The class can then work with any implementation, including a mock in a unit test. *(Slide 13)*

### 6. What is the difference between IoC and DI?

IoC says **who** controls object creation. DI says **how** an object gets its dependencies. IoC is the broader principle, and DI is one way to implement it. *(Slides 25, 27)*

### 7. What types of dependency injection does Spring support?

- **Constructor:** dependencies arrive as constructor arguments.
- **Setter:** Spring calls setter methods after creating the object.
- **Field:** Spring sets an `@Autowired` field directly.

*(Slides 13, 15)*

### 8. Which injection type do you prefer, and why?

Constructor injection for required dependencies. Fields can be `final`, the object is never half-built, and tests can call the constructor without Spring. Use setter injection for optional dependencies. Avoid field injection in production code because it hides dependencies and makes plain unit tests harder.

**Follow-up:** Is `@Autowired` needed on the constructor? Not if the class has only one constructor (since Spring 4.3). *(Slides 15–17; the comparison is beyond the deck)*

### 9. What is the difference between BeanFactory and ApplicationContext?

| Point | BeanFactory | ApplicationContext |
| --- | --- | --- |
| Role | Basic container | Extends BeanFactory with enterprise features |
| Singleton creation | When first requested | At startup, by default |
| Events and message support | No | Yes |
| Typical use | Rarely used directly | Standard choice |

*(Slide 24; the creation timing is beyond the deck)*

### 10. What happens when the Spring container starts?

1. It reads the configuration: XML, annotations or Java classes.
2. It registers a bean definition for each component.
3. It creates the singleton beans, supplying their dependencies.
4. It runs the initialization callbacks.
5. The application can now use the beans.

*(Slides 20, 23)*

## Beans: scopes and lifecycle

### 11. What is a Spring bean? How does it differ from a normal object?

A bean is a Java object that the Spring container creates, configures and manages. An object you create with `new` is not a bean, so Spring does not normally inject its dependencies or run its lifecycle callbacks. *(Slide 28)*

### 12. What bean scopes does Spring support?

| Scope | Objects created | Works in |
| --- | --- | --- |
| singleton (default) | One per container | Any application |
| prototype | A new one each time it is requested | Any application |
| request | One per HTTP request | Web only |
| session | One per user session | Web only |
| application | One per ServletContext | Web only |
| websocket | One per WebSocket session | Web only |

*(Slides 29–30)*

### 13. Is a singleton bean thread-safe?

No, not automatically. Spring guarantees one instance, not safe access to it. Keep singleton services stateless, so threads share no changeable fields.

**Follow-up:** How does it differ from the Singleton design pattern? Spring creates one instance per bean definition per container. The pattern allows one per class loader. *(Beyond the deck)*

### 14. Explain the bean lifecycle.

1. Spring instantiates the bean.
2. It injects the remaining dependencies (fields and setters).
3. It calls Aware interfaces, if implemented.
4. BeanPostProcessors run before initialization.
5. Initialization callbacks run.
6. BeanPostProcessors run after initialization, often wrapping the bean in a proxy.
7. The bean is ready for use.
8. Destruction callbacks run when the container closes.

*(Slide 31)*

### 15. How do you run code after a bean is created or before it is destroyed?

Use `@PostConstruct` and `@PreDestroy`. If several options are present, Spring calls them in this order:

- **Start:** `@PostConstruct`, then `afterPropertiesSet()`, then the custom init method.
- **End:** `@PreDestroy`, then `DisposableBean.destroy()`, then the custom destroy method.

*(Slide 31)*

### 16. What happens when you inject a prototype bean into a singleton?

The singleton receives one prototype instance when it is created and keeps using it. To get a new instance each time, inject `ObjectProvider<T>` and call `getObject()`, or use `@Lookup`.

**Follow-up:** Does Spring destroy prototype beans? No. It hands them over and does not call their destruction callbacks. *(Beyond the deck)*

## Configuration and annotations

### 17. In what ways can you configure Spring beans?

- **XML:** `<bean>` entries in a file such as `applicationContext.xml`.
- **Annotations:** `@Component` and its stereotypes, found by component scanning.
- **Java configuration:** `@Bean` methods in a `@Configuration` class.

New projects mostly combine annotations with Java configuration. XML is still common in older systems. *(Slides 14, 18, 33)*

### 18. What is the difference between @Component and @Bean?

| Point | @Component | @Bean |
| --- | --- | --- |
| Placed on | A class | A method, usually in a `@Configuration` class |
| Registered by | Component scanning | Spring calling the method |
| Best for | Classes you write | Library classes you cannot annotate, or custom creation logic |

*(Slides 18, 34; the comparison is beyond the deck)*

### 19. What are stereotype annotations? How do they differ?

`@Component` marks any Spring-managed class. The others are specialised forms of it:

- `@Controller` handles web requests.
- `@Service` holds business logic.
- `@Repository` handles data access.

**Follow-up:** Is the difference only naming? No. Spring MVC looks for request mappings on `@Controller` classes, and `@Repository` allows database exceptions to be translated into Spring’s `DataAccessException`. `@Service` adds no behaviour of its own. *(Slides 34, 36; the follow-up is beyond the deck)*

### 20. How does @Autowired find the right bean?

It matches by type first. If several beans match, Spring considers `@Qualifier` and `@Primary`, then falls back to the field or parameter name. If nothing matches, startup fails, unless the dependency is marked optional. *(Slide 34; the matching order is beyond the deck)*

### 21. Two beans implement the same interface. How do you choose one?

Without a choice, Spring throws `NoUniqueBeanDefinitionException`. Put `@Primary` on the default bean, or name the one you want with `@Qualifier`:

```java
public Car(@Qualifier("petrolEngine") Engine engine) {
    this.engine = engine;
}
```

*(Beyond the deck)*

### 22. What does @ComponentScan do?

It tells Spring which packages to search for annotated classes, and registers each one as a bean. With no package given, it scans the package of the class it is on, plus all sub-packages. *(Slide 35)*

### 23. What does @Configuration do?

It marks a class as a source of bean definitions, usually through `@Bean` methods.

**Follow-up:** If one `@Bean` method calls another, do you get two objects? Not by default. Spring proxies the `@Configuration` class, so the call returns the existing singleton. *(Slides 18, 34; the follow-up is beyond the deck)*

## Spring MVC

### 24. What is Spring MVC?

Spring MVC is Spring’s web framework based on the Model-View-Controller pattern. The model carries data, the view displays it, and the controller handles requests. *(Slide 40)*

### 25. What is DispatcherServlet?

It is the front controller of Spring MVC: the single entry point for incoming requests. It finds the right controller, invokes it, resolves the view and returns the response. *(Slide 41)*

### 26. How does a request flow through Spring MVC?

1. The client sends an HTTP request.
2. DispatcherServlet receives it and uses a HandlerMapping to find the controller method.
3. The controller calls the service, which calls the repository.
4. The repository reads or writes the database.
5. The controller adds data to the model and returns a view name.
6. A ViewResolver finds the view, and the rendered page goes back to the client.

For a `@RestController`, step 6 changes: the returned object is written to the response body, usually as JSON. *(Slides 11, 41–42; HandlerMapping and ViewResolver are beyond the deck)*

### 27. How do you pass data from a controller to a view?

Add it to the `Model`, then return the view name:

```java
@GetMapping("/employee")
public String getEmployee(Model model) {
    model.addAttribute("employee", emp);
    return "employee";
}
```

*(Slide 42)*

### 28. What is the difference between @Controller and @RestController?

| Point | @Controller | @RestController |
| --- | --- | --- |
| Returns | Usually a view name | Data, usually JSON |
| `@ResponseBody` | Needed to return data | Included |
| Typical client | Thymeleaf or JSP pages | React, Angular, mobile apps |

`@RestController` = `@Controller` + `@ResponseBody`. *(Slide 47)*

## Spring Boot

### 29. What is Spring Boot, and why do we need it?

Spring Boot is built on the Spring Framework and makes it quick to create standalone, production-ready applications. It removes most manual setup through auto-configuration, starter dependencies and embedded servers. *(Slides 38–39)*

### 30. What is the difference between Spring Framework and Spring Boot?

| Point | Spring Framework | Spring Boot |
| --- | --- | --- |
| Purpose | Core features: IoC, DI, MVC | Faster setup on top of Spring |
| Configuration | More manual | Auto-configured |
| Server | Traditionally external | Embedded, such as Tomcat |
| Dependencies | Chosen individually | Grouped in starters |

*(Slide 43)*

### 31. What does @SpringBootApplication do?

It combines three annotations:

- `@SpringBootConfiguration` marks the class as configuration.
- `@EnableAutoConfiguration` turns on auto-configuration.
- `@ComponentScan` finds components in the main class’s package and below.

*(Slide 45)*

### 32. How does auto-configuration work?

Spring Boot checks which libraries are on the classpath, which beans exist and which properties are set. It then adds only the configuration that fits, using conditions such as `@ConditionalOnClass` and `@ConditionalOnMissingBean`. If you define your own bean, Boot’s default usually backs off. *(Slides 44–45; the conditions are beyond the deck)*

### 33. What are starter dependencies and embedded servers?

A starter is one dependency that brings in a compatible set of libraries for a job, such as building web applications. An embedded server is packaged inside the application, so it runs with `java -jar` and needs no separate Tomcat installation. *(Slide 44)*

### 34. What is Spring Boot Actuator?

Actuator adds monitoring and management endpoints, such as `/actuator/health` and `/actuator/metrics`. Expose only the endpoints you need, and secure the sensitive ones. *(Slide 44; the endpoints are beyond the deck)*

## Web services and REST

### 35. What is REST, and what are its key characteristics?

REST (Representational State Transfer) is an architectural style for networked applications. Resources are identified by URIs and handled with standard HTTP methods. Communication is stateless: each request carries everything the server needs to process it. *(Slides 51–52)*

### 36. What is the difference between SOAP and REST?

| Point | SOAP | REST |
| --- | --- | --- |
| Type | Protocol with a formal specification | Architectural style |
| Format | XML only | JSON, XML, HTML, plain text |
| Contract | WSDL | None required; OpenAPI is common |

*(Slide 50; OpenAPI is beyond the deck)*

### 37. Which HTTP methods map to CRUD? How do POST and PUT differ?

POST creates, GET reads, PUT updates and DELETE deletes. PUT is idempotent: sending the same request twice leaves the same result as sending it once. POST is not, so repeating it may create a second record. *(Slide 51; idempotency is beyond the deck)*

## Code and scenario questions

### 38. What is wrong with this code, and how would you fix it?

```java
class Car {
    Engine engine = new Engine();
    public void drive() { engine.start(); }
}
```

`Car` is tightly coupled to one `Engine` class, so you cannot swap or mock the engine without editing `Car`. Inject it instead:

```java
@Component
public class Car {
    private final Engine engine;

    public Car(Engine engine) {
        this.engine = engine;
    }

    public void drive() { engine.start(); }
}
```

For full flexibility, make `Engine` an interface. *(Slides 16, 21–22)*

### 39. An @Autowired field is null at runtime. What do you check?

- Was the object created with `new` instead of being taken from Spring?
- Is the field being used inside the constructor? Field injection happens after the constructor runs.
- In XML configuration, is `<context:annotation-config/>` missing? Without it, `@Autowired` is ignored.
- Is the field `static`? Spring does not inject static fields.

If the class is simply outside the scanned packages, you usually see `NoSuchBeanDefinitionException` rather than a null. *(Slides 17, 31, 35)*

### 40. What does this code print?

```java
@Component
@Scope("prototype")
public class Engine { }

// In main, with component scanning on:
Engine a = context.getBean(Engine.class);
Engine b = context.getBean(Engine.class);
System.out.println(a == b);
```

It prints `false`, because a prototype bean is created on every request to the container. Remove `@Scope` and it prints `true`, because singleton is the default. *(Slides 29–30)*
