# 🌱 Spring Framework - Complete Guide

## What is Spring Framework?

Spring is a powerful, lightweight, open-source Java framework for building enterprise applications. It provides comprehensive infrastructure support and simplifies Java development.

---

## 🏗️ Core Concepts

### 1. Inversion of Control (IoC)
- The framework controls object creation and lifecycle
- Objects don't create their dependencies; Spring injects them
- Makes code loosely coupled and easier to test

```java
// Without IoC - tightly coupled
public class OrderService {
    private PaymentService paymentService = new PaymentService(); // Hard dependency
}

// With IoC - loosely coupled
public class OrderService {
    private PaymentService paymentService; // Injected by Spring
    
    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

### 2. Dependency Injection (DI)
Three ways to inject dependencies:

| Type | Example |
|------|---------|
| Constructor Injection | `@Autowired` on constructor (recommended) |
| Setter Injection | `@Autowired` on setter method |
| Field Injection | `@Autowired` on field directly |

```java
// Constructor Injection (Recommended)
@Service
public class UserService {
    private final UserRepository userRepository;
    
    @Autowired
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

### 3. Spring Beans
- Objects managed by Spring IoC container
- Defined using annotations or XML configuration
- Default scope is **Singleton**

**Bean Scopes:**

| Scope | Description |
|-------|-------------|
| `singleton` | One instance per Spring container (default) |
| `prototype` | New instance every time requested |
| `request` | One instance per HTTP request |
| `session` | One instance per HTTP session |

---

## 📦 Spring Modules

```
┌─────────────────────────────────────────────────────────────┐
│                      Spring Framework                        │
├─────────────┬─────────────┬─────────────┬──────────────────┤
│  Spring     │  Spring     │  Spring     │  Spring          │
│  Core       │  MVC        │  Data       │  Security        │
├─────────────┼─────────────┼─────────────┼──────────────────┤
│  Spring     │  Spring     │  Spring     │  Spring          │
│  AOP        │  Boot       │  Cloud      │  Batch           │
└─────────────┴─────────────┴─────────────┴──────────────────┘
```

| Module | Purpose |
|--------|---------|
| **Spring Core** | IoC container, DI, Bean management |
| **Spring MVC** | Web applications, REST APIs |
| **Spring Data** | Database access (JPA, JDBC, MongoDB) |
| **Spring Security** | Authentication & Authorization |
| **Spring AOP** | Aspect-Oriented Programming |
| **Spring Boot** | Rapid application development |
| **Spring Cloud** | Microservices, distributed systems |
| **Spring Batch** | Batch processing |

---

## 🎯 Important Annotations

### Core Annotations

| Annotation | Description |
|------------|-------------|
| `@Component` | Generic Spring-managed component |
| `@Service` | Business logic layer |
| `@Repository` | Data access layer |
| `@Controller` | Web controller (returns views) |
| `@RestController` | REST API controller (returns JSON) |
| `@Configuration` | Java-based configuration class |
| `@Bean` | Method that produces a bean |
| `@Autowired` | Automatic dependency injection |
| `@Qualifier` | Specify which bean to inject |
| `@Value` | Inject values from properties |

### Web Annotations

| Annotation | Description |
|------------|-------------|
| `@RequestMapping` | Map URL to controller/method |
| `@GetMapping` | Handle GET requests |
| `@PostMapping` | Handle POST requests |
| `@PutMapping` | Handle PUT requests |
| `@DeleteMapping` | Handle DELETE requests |
| `@PathVariable` | Extract value from URL path |
| `@RequestParam` | Extract query parameters |
| `@RequestBody` | Bind request body to object |
| `@ResponseBody` | Return data as response body |

### Spring Boot Annotations

| Annotation | Description |
|------------|-------------|
| `@SpringBootApplication` | Main application class |
| `@EnableAutoConfiguration` | Enable auto-configuration |
| `@ComponentScan` | Scan for components |

---

## 🚀 Spring Boot vs Spring Framework

| Feature | Spring Framework | Spring Boot |
|---------|-----------------|-------------|
| Configuration | Manual (XML/Java) | Auto-configuration |
| Server | External server needed | Embedded server |
| Setup Time | Longer | Quick |
| Dependencies | Manual management | Starter dependencies |
| Production Ready | Need setup | Built-in (Actuator) |

---

## 📁 Spring Boot Project Structure

```
my-spring-app/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/app/
│   │   │       ├── Application.java          # Main class
│   │   │       ├── controller/               # REST Controllers
│   │   │       ├── service/                  # Business Logic
│   │   │       ├── repository/               # Data Access
│   │   │       ├── model/                    # Entity classes
│   │   │       └── dto/                      # Data Transfer Objects
│   │   └── resources/
│   │       ├── application.properties        # Configuration
│   │       ├── static/                       # Static files (CSS, JS)
│   │       └── templates/                    # View templates
│   └── test/                                 # Unit tests
├── pom.xml                                   # Maven dependencies
└── README.md
```

---

## 🔄 Spring MVC Request Flow

```
Client Request
      ↓
┌─────────────────┐
│ DispatcherServlet │  (Front Controller)
└────────┬────────┘
         ↓
┌─────────────────┐
│ HandlerMapping  │  (Find Controller)
└────────┬────────┘
         ↓
┌─────────────────┐
│   Controller    │  (Process Request)
└────────┬────────┘
         ↓
┌─────────────────┐
│    Service      │  (Business Logic)
└────────┬────────┘
         ↓
┌─────────────────┐
│   Repository    │  (Database Access)
└────────┬────────┘
         ↓
   Response (JSON/View)
```

---

## 💾 Spring Data JPA Example

### Entity Class

```java
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String name;
    
    @Column(unique = true)
    private String email;
    
    // Getters and Setters
}
```

### Repository Interface

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    List<User> findByName(String name);
    Optional<User> findByEmail(String email);
    List<User> findByNameContaining(String keyword);
}
```

### Service Class

```java
@Service
public class UserService {
    
    private final UserRepository userRepository;
    
    @Autowired
    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }
    
    public User getUserById(Long id) {
        return userRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("User not found"));
    }
    
    public User saveUser(User user) {
        return userRepository.save(user);
    }
    
    public void deleteUser(Long id) {
        userRepository.deleteById(id);
    }
}
```

### Controller Class

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping
    public List<User> getAllUsers() {
        return userService.getAllUsers();
    }
    
    @GetMapping("/{id}")
    public User getUserById(@PathVariable Long id) {
        return userService.getUserById(id);
    }
    
    @PostMapping
    public User createUser(@RequestBody User user) {
        return userService.saveUser(user);
    }
    
    @DeleteMapping("/{id}")
    public void deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
    }
}
```

---

## 🔐 Spring Security Basics

### Security Configuration

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/api/**").authenticated()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard")
                .permitAll()
            )
            .logout(logout -> logout
                .logoutUrl("/logout")
                .logoutSuccessUrl("/login")
            );
        return http.build();
    }
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

### User Details Service

```java
@Service
public class CustomUserDetailsService implements UserDetailsService {
    
    @Autowired
    private UserRepository userRepository;
    
    @Override
    public UserDetails loadUserByUsername(String username) {
        User user = userRepository.findByEmail(username)
            .orElseThrow(() -> new UsernameNotFoundException("User not found"));
        
        return new org.springframework.security.core.userdetails.User(
            user.getEmail(),
            user.getPassword(),
            Collections.singletonList(new SimpleGrantedAuthority("ROLE_USER"))
        );
    }
}
```

---

## ⚙️ application.properties Examples

```properties
# ===================================
# SERVER CONFIGURATION
# ===================================
server.port=8080
server.servlet.context-path=/api

# ===================================
# DATABASE CONFIGURATION (MySQL)
# ===================================
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# ===================================
# DATABASE CONFIGURATION (PostgreSQL)
# ===================================
# spring.datasource.url=jdbc:postgresql://localhost:5432/mydb
# spring.datasource.username=postgres
# spring.datasource.password=password

# ===================================
# DATABASE CONFIGURATION (H2 - In Memory)
# ===================================
# spring.datasource.url=jdbc:h2:mem:testdb
# spring.h2.console.enabled=true

# ===================================
# JPA / HIBERNATE
# ===================================
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# ===================================
# LOGGING
# ===================================
logging.level.root=INFO
logging.level.com.example=DEBUG
logging.level.org.springframework.web=DEBUG
logging.file.name=app.log

# ===================================
# CUSTOM PROPERTIES
# ===================================
app.name=My Application
app.version=1.0.0
app.description=A Spring Boot Application
```

---

## 🧪 Testing in Spring Boot

### Unit Test Example

```java
@SpringBootTest
class UserServiceTest {
    
    @MockBean
    private UserRepository userRepository;
    
    @Autowired
    private UserService userService;
    
    @Test
    void testGetAllUsers() {
        // Arrange
        List<User> users = Arrays.asList(
            new User(1L, "John", "john@example.com"),
            new User(2L, "Jane", "jane@example.com")
        );
        when(userRepository.findAll()).thenReturn(users);
        
        // Act
        List<User> result = userService.getAllUsers();
        
        // Assert
        assertEquals(2, result.size());
        verify(userRepository, times(1)).findAll();
    }
}
```

### Controller Test Example

```java
@WebMvcTest(UserController.class)
class UserControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    void testGetAllUsers() throws Exception {
        mockMvc.perform(get("/api/users"))
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON));
    }
}
```

---

## 📚 Key Principles

| Principle | Description |
|-----------|-------------|
| **POJO-based** | Work with plain Java objects |
| **Loose Coupling** | Components are independent |
| **Convention over Configuration** | Sensible defaults |
| **Testability** | Easy to write unit tests |
| **Modularity** | Use only what you need |
| **DRY** | Don't Repeat Yourself |

---

## 🛠️ Common Spring Boot Starters

| Starter | Purpose |
|---------|---------|
| `spring-boot-starter-web` | Web applications, REST APIs |
| `spring-boot-starter-data-jpa` | JPA with Hibernate |
| `spring-boot-starter-security` | Security features |
| `spring-boot-starter-test` | Testing support |
| `spring-boot-starter-validation` | Bean validation |
| `spring-boot-starter-actuator` | Production monitoring |
| `spring-boot-starter-thymeleaf` | Thymeleaf templates |
| `spring-boot-starter-mail` | Email support |

---

## 🔗 Useful Resources

- **Official Documentation:** https://spring.io/projects/spring-framework
- **Spring Boot:** https://spring.io/projects/spring-boot
- **Spring Initializr:** https://start.spring.io
- **Spring Guides:** https://spring.io/guides
- **Baeldung Tutorials:** https://www.baeldung.com
- **Spring Boot Reference:** https://docs.spring.io/spring-boot/docs/current/reference/html/

---

## 📝 Quick Reference Card

```
@SpringBootApplication  → Main class
@RestController         → REST API controller
@Service               → Business logic
@Repository            → Data access
@Autowired             → Inject dependency
@GetMapping("/path")   → Handle GET request
@PostMapping("/path")  → Handle POST request
@PathVariable          → URL path parameter
@RequestParam          → Query parameter
@RequestBody           → JSON body to object
```

---

*Last Updated: December 2025*

