# Spring Boot Best Practices & Production Readiness Guide

## Overview

This document provides a comprehensive guide to building production-grade, industry-standard Spring Boot REST API applications in 2026. It covers essential best practices, recommended technology stacks, and implementation patterns for creating scalable, maintainable, and secure applications. All tools and technologies recommended are free and open-source unless explicitly noted.

---

## Part 1: Essential Project Architecture & Structure

### ✅ Recommended Project Structure

#### 1. **Clean Architecture Pattern**

**Standard Package Structure:**
```
src/main/java/com/yourcompany/yourapp/
├── config/          # Configuration classes
├── controller/      # REST controllers
├── dto/            # Data Transfer Objects
├── entity/         # JPA entities
├── repository/     # Data access layer
├── service/        # Business logic layer
├── security/       # Security-related classes
├── exception/      # Custom exceptions and handlers
├── validator/      # Custom validation annotations
└── util/           # Utility classes
```

**Best Practices:**
- Follow three-tier architecture: Controller → Service → Repository
- Organize packages by concern, not by layer
- Use dependency injection through constructor injection (preferred over field injection)
- Apply Single Responsibility Principle to each class
- Keep business logic in service layer, not in controllers

**Why This Matters:**
- Separation of concerns makes code maintainable and testable
- Clear boundaries between layers enable independent testing and modification
- Constructor injection ensures dependencies are immutable and required at object creation
- Facilitates team collaboration and code reviews

#### 2. **Modern Java & Spring Boot Versions**

**Recommended Build Configuration (Gradle):**
```gradle
plugins {
    id 'org.springframework.boot' version '4.0.0'
    id 'io.spring.dependency-management' version '1.1.5'
    id 'java'
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.springframework.boot:spring-boot-starter-security'

    // Lombok for reducing boilerplate
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'

    // Database
    runtimeOnly 'org.postgresql:postgresql'

    // Documentation
    implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.7.0'

    // Testing
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'org.testcontainers:testcontainers:1.20.4'
    testImplementation 'org.testcontainers:postgresql:1.20.4'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

**Recommended Build Configuration (Maven):**
```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.0.0</version>
</parent>

<properties>
    <java.version>21</java.version>
    <springdoc.version>2.7.0</springdoc.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <!-- Add other dependencies as needed -->
</dependencies>
```

**Why This Matters:**
- Latest features and security patches
- Java 21 LTS provides Virtual Threads, Pattern Matching, Record Classes
- Modern build tools improve development experience
- Dependency management prevents version conflicts

---

## Part 2: Core Components & Best Practices

### 🚨 Critical Components for Production

#### 1. **Input Validation**

**Entity/DTO Example:**
```java
import jakarta.validation.constraints.*;
import lombok.Data;

@Data
public class UserCreateRequest {

    @NotBlank(message = "Name is required")
    @Size(min = 2, max = 50, message = "Name must be between 2 and 50 characters")
    private String name;

    @Email(message = "Invalid email format")
    @NotBlank(message = "Email is required")
    private String email;

    @Min(value = 0, message = "Age must not be negative")
    @Max(value = 120, message = "Age must be realistic")
    private Integer age;
}
```

**Controller Validation:**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @PostMapping
    public ResponseEntity<UserResponse> createUser(
            @Valid @RequestBody UserCreateRequest request) {
        // Validation automatically triggered
        UserResponse response = userService.createUser(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }
}
```

**Best Practices:**
- Use Jakarta Bean Validation annotations
- Create custom validation annotations for business rules
- Use DTOs to separate API models from database entities
- Provide clear, user-friendly error messages

**Why This Matters:**
- Prevents invalid data from entering your system
- Centralized validation rules are easier to maintain
- Automatic validation saves writing manual if-else checks
- Better user experience with meaningful error messages

#### 2. **Global Exception Handling**

**Custom Exception:**
```java
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(Long id) {
        super("Resource not found with ID: " + id);
    }
}
```

**Error Response Structure:**
```java
import lombok.Builder;
import lombok.Data;
import java.time.LocalDateTime;
import java.util.List;

@Data
@Builder
public class ErrorResponse {
    private String code;
    private String message;
    private List<String> details;
    private String path;
    private LocalDateTime timestamp;
    private int status;
}
```

**Global Exception Handler:**
```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;

import java.util.stream.Collectors;

@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(
            ResourceNotFoundException ex,
            WebRequest request) {

        ErrorResponse error = ErrorResponse.builder()
                .code("RESOURCE_NOT_FOUND")
                .message(ex.getMessage())
                .path(request.getDescription(false).replace("uri=", ""))
                .timestamp(LocalDateTime.now())
                .status(HttpStatus.NOT_FOUND.value())
                .build();

        log.warn("Resource not found: {}", ex.getMessage());
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationExceptions(
            MethodArgumentNotValidException ex,
            WebRequest request) {

        List<String> details = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(error -> error.getField() + ": " + error.getDefaultMessage())
                .collect(Collectors.toList());

        ErrorResponse error = ErrorResponse.builder()
                .code("VALIDATION_ERROR")
                .message("Input validation failed")
                .details(details)
                .path(request.getDescription(false).replace("uri=", ""))
                .timestamp(LocalDateTime.now())
                .status(HttpStatus.BAD_REQUEST.value())
                .build();

        log.warn("Validation error: {}", details);
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(error);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnhandledException(
            Exception ex,
            WebRequest request) {

        log.error("Unhandled exception", ex);

        ErrorResponse error = ErrorResponse.builder()
                .code("INTERNAL_ERROR")
                .message("An unexpected error occurred")
                .path(request.getDescription(false).replace("uri=", ""))
                .timestamp(LocalDateTime.now())
                .status(HttpStatus.INTERNAL_SERVER_ERROR.value())
                .build();

        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
    }
}
```

**Best Practices:**
- Use `@RestControllerAdvice` for centralized exception handling
- Create custom exceptions for domain-specific errors
- Return consistent error response structure
- Log exceptions appropriately (INFO for expected, ERROR for unexpected)
- Never expose sensitive information in error messages

#### 3. **RESTful API Design**

**Standard Controller Pattern:**
```java
@RestController
@RequestMapping("/api/users")
@Tag(name = "User Management", description = "User management APIs")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping
    @Operation(summary = "Get all users", description = "Retrieve all users with pagination")
    public ResponseEntity<Page<UserResponse>> getAllUsers(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size,
            @RequestParam(defaultValue = "name") String sortBy) {
        Page<UserResponse> users = userService.getAllUsers(page, size, sortBy);
        return ResponseEntity.ok(users);
    }

    @GetMapping("/{id}")
    @Operation(summary = "Get user by ID", description = "Returns a single user")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "User found"),
        @ApiResponse(responseCode = "404", description = "User not found")
    })
    public ResponseEntity<UserResponse> getUserById(
            @Parameter(description = "User ID") @PathVariable Long id) {
        UserResponse user = userService.getUserById(id);
        return ResponseEntity.ok(user);
    }

    @PostMapping
    @Operation(summary = "Create user", description = "Creates a new user")
    public ResponseEntity<UserResponse> createUser(
            @Valid @RequestBody UserCreateRequest request) {
        UserResponse created = userService.createUser(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }

    @PutMapping("/{id}")
    @Operation(summary = "Update user", description = "Updates an existing user")
    public ResponseEntity<UserResponse> updateUser(
            @PathVariable Long id,
            @Valid @RequestBody UserUpdateRequest request) {
        UserResponse updated = userService.updateUser(id, request);
        return ResponseEntity.ok(updated);
    }

    @DeleteMapping("/{id}")
    @Operation(summary = "Delete user", description = "Deletes a user")
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
        return ResponseEntity.noContent().build();
    }
}
```

**RESTful Design Principles:**
- Use nouns, not verbs, in resource names
- Use appropriate HTTP methods (GET, POST, PUT, DELETE, PATCH)
- Return appropriate status codes (200, 201, 204, 400, 404, 500)
- Implement pagination for list endpoints
- Use query parameters for filtering and sorting
- Version your APIs (/api/v1/users)

**Why This Matters:**
- RESTful APIs are industry standard
- Predictable behavior for API consumers
- Easy to consume from frontend frameworks and mobile apps
- Better caching and scalability

---

## Part 3: Database & Persistence Layer

### 🗄️ Database Setup

#### 1. **Entity Definition**

**JPA Entity Example:**
```java
import jakarta.persistence.*;
import lombok.Data;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;
import java.time.LocalDateTime;

@Data
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 50, unique = true)
    private String username;

    @Column(nullable = false, length = 100)
    private String email;

    @Column
    private Integer age;

    @Column(name = "created_at", updatable = false)
    @CreationTimestamp
    private LocalDateTime createdAt;

    @Column(name = "updated_at")
    @UpdateTimestamp
    private LocalDateTime updatedAt;
}
```

#### 2. **Repository Layer**

**Spring Data JPA Repository:**
```java
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {

    Optional<User> findByEmail(String email);

    List<User> findByAgeGreaterThan(Integer age);

    @Query("SELECT u FROM User u WHERE u.username LIKE %:keyword%")
    Page<User> searchByUsername(@Param("keyword") String keyword, Pageable pageable);

    boolean existsByEmail(String email);
}
```

#### 3. **Database Migration with Flyway**

**SQL Migration File:**
```sql
-- src/main/resources/db/migration/V1__Create_users_table.sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL,
    age INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
```

**Build Configuration:**
```gradle
// build.gradle
dependencies {
    implementation 'org.flywaydb:flyway-core:10.18.2'
    implementation 'org.flywaydb:flyway-database-postgresql:10.18.2'
}
```

**Configuration:**
```properties
# application.properties
spring.datasource.url=jdbc:postgresql://localhost:5432/yourdb
spring.datasource.username=youruser
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.format_sql=true

# Flyway configuration
spring.flyway.enabled=true
spring.flyway.baseline-on-migrate=true
spring.flyway.locations=classpath:db/migration
```

**Best Practices:**
- Always use database migrations, never auto-DDL in production
- Version migrations properly (V1__, V2__, etc.)
- Write backward-compatible migrations
- Add indexes for frequently queried columns
- Use transactions for data consistency

---

## Part 4: Configuration Management

### ⚙️ Multi-Environment Configuration

#### 1. **Profile-Based Configuration**

**File Structure:**
```
src/main/resources/
├── application.properties           # Common config
├── application-dev.properties       # Development
├── application-test.properties      # Testing
└── application-prod.properties      # Production
```

**Common Configuration (application.properties):**
```properties
spring.profiles.active=dev
spring.application.name=your-application
server.port=${PORT:8080}

# Logging
logging.level.root=INFO
logging.pattern.console=%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n

# Jackson JSON
spring.jackson.serialization.write-dates-as-timestamps=false
spring.jackson.time-zone=UTC
```

**Development Configuration (application-dev.properties):**
```properties
# Development - H2 in-memory database
spring.datasource.url=jdbc:h2:mem:devdb
spring.datasource.driverClassName=org.h2.Driver
spring.jpa.hibernate.ddl-auto=create-drop
spring.h2.console.enabled=true

# Logging
logging.level.com.yourcompany.yourapp=DEBUG
logging.level.org.springframework.web=INFO
```

**Production Configuration (application-prod.properties):**
```properties
# Production - PostgreSQL
spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/proddb}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false

# Logging
logging.level.com.yourcompany.yourapp=WARN
logging.file.name=logs/application.log
logging.logback.rollingpolicy.max-file-size=10MB
logging.logback.rollingpolicy.max-history=30

# Actuator
management.endpoints.web.exposure.include=health,info,metrics
management.endpoint.health.show-details=when-authorized
```

#### 2. **Configuration Properties Class**

```java
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.annotation.Configuration;
import lombok.Data;

@Data
@Configuration
@ConfigurationProperties(prefix = "app")
public class ApplicationProperties {

    private String name;
    private String version;
    private Security security = new Security();

    @Data
    public static class Security {
        private String jwtSecret;
        private Long jwtExpiration = 604800L; // 7 days
    }
}
```

**Usage:**
```properties
# application.properties
app.name=My Application
app.version=1.0.0
app.security.jwt-secret=${JWT_SECRET:default-secret-key-change-in-production}
app.security.jwt-expiration=604800
```

**Best Practices:**
- Never commit secrets to version control
- Use environment variables for sensitive data
- Provide sensible defaults for non-sensitive configuration
- Document all configuration properties
- Use profiles for different environments

---

## Part 5: Security Implementation

### 🔐 Authentication & Authorization

#### 1. **Spring Security Configuration**

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

import java.util.Arrays;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthenticationFilter;

    public SecurityConfig(JwtAuthenticationFilter jwtAuthenticationFilter) {
        this.jwtAuthenticationFilter = jwtAuthenticationFilter;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                .csrf(csrf -> csrf.disable())
                .cors(cors -> cors.configurationSource(corsConfigurationSource()))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/auth/**").permitAll()
                        .requestMatchers("/swagger-ui/**", "/v3/api-docs/**").permitAll()
                        .requestMatchers("/actuator/health").permitAll()
                        .anyRequest().authenticated()
                )
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
                )
                .addFilterBefore(jwtAuthenticationFilter,
                        UsernamePasswordAuthenticationFilter.class)
                .build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public AuthenticationManager authenticationManager(
            AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuration = new CorsConfiguration();
        configuration.setAllowedOrigins(Arrays.asList("http://localhost:3000"));
        configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        configuration.setAllowedHeaders(Arrays.asList("*"));
        configuration.setAllowCredentials(true);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", configuration);
        return source;
    }
}
```

#### 2. **JWT Utilities**

```java
import com.auth0.jwt.JWT;
import com.auth0.jwt.algorithms.Algorithm;
import com.auth0.jwt.exceptions.JWTVerificationException;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Component;

import java.time.Instant;
import java.time.temporal.ChronoUnit;

@Component
@Slf4j
public class JwtUtil {

    @Value("${app.security.jwt-secret}")
    private String jwtSecret;

    @Value("${app.security.jwt-expiration}")
    private Long jwtExpiration;

    public String generateToken(UserDetails userDetails) {
        return JWT.create()
                .withSubject(userDetails.getUsername())
                .withIssuedAt(Instant.now())
                .withExpiresAt(Instant.now().plus(jwtExpiration, ChronoUnit.SECONDS))
                .sign(Algorithm.HMAC256(jwtSecret));
    }

    public String extractUsername(String token) {
        return JWT.require(Algorithm.HMAC256(jwtSecret))
                .build()
                .verify(token)
                .getSubject();
    }

    public boolean isValidToken(String token, UserDetails userDetails) {
        try {
            String username = extractUsername(token);
            return username.equals(userDetails.getUsername()) && !isTokenExpired(token);
        } catch (JWTVerificationException e) {
            log.error("Invalid JWT token: {}", e.getMessage());
            return false;
        }
    }

    private boolean isTokenExpired(String token) {
        return JWT.require(Algorithm.HMAC256(jwtSecret))
                .build()
                .verify(token)
                .getExpiresAt()
                .isBefore(Instant.now());
    }
}
```

#### 3. **JWT Authentication Filter**

```java
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtUtil jwtUtil;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {

        final String authHeader = request.getHeader("Authorization");
        final String jwt;
        final String username;

        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        jwt = authHeader.substring(7);
        username = jwtUtil.extractUsername(jwt);

        if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = userDetailsService.loadUserByUsername(username);

            if (jwtUtil.isValidToken(jwt, userDetails)) {
                UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(
                                userDetails,
                                null,
                                userDetails.getAuthorities()
                        );
                authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }

        filterChain.doFilter(request, response);
    }
}
```

**Best Practices:**
- Use JWT for stateless authentication
- Never store JWTs in local storage (use httpOnly cookies)
- Implement proper CORS configuration
- Use strong encryption algorithms (HMAC256, RSA)
- Set appropriate token expiration times
- Implement refresh token mechanism for better security

---

## Part 6: API Documentation

### 📚 OpenAPI/Swagger Documentation

#### 1. **OpenAPI Configuration**

```java
import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Contact;
import io.swagger.v3.oas.models.info.Info;
import io.swagger.v3.oas.models.info.License;
import io.swagger.v3.oas.models.servers.Server;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.List;

@Configuration
public class OpenApiConfig {

    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
                .info(new Info()
                        .title("Your API Title")
                        .version("1.0")
                        .description("API description here")
                        .contact(new Contact()
                                .name("Your Team")
                                .email("team@example.com")
                                .url("https://example.com"))
                        .license(new License()
                                .name("Apache 2.0")
                                .url("https://www.apache.org/licenses/LICENSE-2.0.html")))
                .servers(List.of(
                        new Server().url("http://localhost:8080").description("Development"),
                        new Server().url("https://api.example.com").description("Production")
                ));
    }
}
```

#### 2. **Annotating Controllers**

```java
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.responses.ApiResponses;
import io.swagger.v3.oas.annotations.tags.Tag;

@Tag(name = "User Management", description = "APIs for managing users")
public class UserController {

    @Operation(summary = "Get user by ID", description = "Returns a single user")
    @ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "User found",
                content = @Content(schema = @Schema(implementation = UserResponse.class))),
        @ApiResponse(responseCode = "404", description = "User not found"),
        @ApiResponse(responseCode = "401", description = "Unauthorized")
    })
    @GetMapping("/{id}")
    public ResponseEntity<UserResponse> getUserById(
            @Parameter(description = "User ID", example = "1")
            @PathVariable Long id) {
        // Implementation
    }
}
```

**Access Documentation:**
- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`
- OpenAPI YAML: `http://localhost:8080/v3/api-docs.yaml`

**Best Practices:**
- Document all endpoints with meaningful descriptions
- Provide example values for parameters
- Include all possible response codes
- Group related endpoints with tags
- Keep documentation updated with code changes

---

## Part 7: Logging & Monitoring

### 📊 Structured Logging

#### 1. **Logback Configuration**

```xml
<!-- src/main/resources/logback-spring.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <springProfile name="dev">
        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n</pattern>
            </encoder>
        </appender>
        <root level="DEBUG">
            <appender-ref ref="CONSOLE"/>
        </root>
    </springProfile>

    <springProfile name="prod">
        <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
            <file>logs/application.log</file>
            <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
                <fileNamePattern>logs/application-%d{yyyy-MM-dd}.log</fileNamePattern>
                <maxHistory>30</maxHistory>
            </rollingPolicy>
            <encoder>
                <pattern>%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n</pattern>
            </encoder>
        </appender>
        <root level="INFO">
            <appender-ref ref="FILE"/>
        </root>
    </springProfile>
</configuration>
```

#### 2. **Structured Logging in Code**

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

@Slf4j
@Service
public class UserService {

    private final UserRepository userRepository;

    public User createUser(UserCreateRequest request) {
        log.info("Creating new user with email: {}", request.getEmail());

        try {
            User user = new User();
            user.setEmail(request.getEmail());
            user.setUsername(request.getUsername());

            User created = userRepository.save(user);
            log.debug("User created successfully with ID: {}", created.getId());

            return created;
        } catch (Exception e) {
            log.error("Failed to create user with email: {}", request.getEmail(), e);
            throw new UserCreationException("Failed to create user", e);
        }
    }
}
```

#### 3. **Spring Boot Actuator**

**Build Configuration:**
```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    runtimeOnly 'io.micrometer:micrometer-registry-prometheus'
}
```

**Configuration:**
```properties
# application-prod.properties
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.health.show-details=when-authorized
management.metrics.export.prometheus.enabled=true

# Custom application info
info.app.name=${spring.application.name}
info.app.version=${project.version}
info.app.description=Your application description
```

**Access Endpoints:**
- Health: `http://localhost:8080/actuator/health`
- Metrics: `http://localhost:8080/actuator/metrics`
- Prometheus: `http://localhost:8080/actuator/prometheus`
- Info: `http://localhost:8080/actuator/info`

**Best Practices:**
- Use appropriate log levels (ERROR, WARN, INFO, DEBUG, TRACE)
- Include relevant context in log messages
- Log exceptions with full stack trace
- Don't log sensitive information (passwords, tokens)
- Use structured logging for better searchability
- Set up alerts for critical errors

---

## Part 8: Testing Strategy

### 🧪 Comprehensive Testing

#### 1. **Unit Testing**

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;

import java.util.List;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
@DisplayName("UserService Unit Tests")
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    @DisplayName("Should return user when valid ID is provided")
    void getUserById_WhenValidId_ShouldReturnUser() {
        // Given
        Long userId = 1L;
        User user = new User();
        user.setId(userId);
        user.setUsername("testuser");

        when(userRepository.findById(userId)).thenReturn(Optional.of(user));

        // When
        UserResponse result = userService.getUserById(userId);

        // Then
        assertNotNull(result);
        assertEquals(userId, result.getId());
        assertEquals("testuser", result.getUsername());
        verify(userRepository, times(1)).findById(userId);
    }

    @Test
    @DisplayName("Should throw exception when user not found")
    void getUserById_WhenUserNotFound_ShouldThrowException() {
        // Given
        Long userId = 999L;
        when(userRepository.findById(userId)).thenReturn(Optional.empty());

        // When & Then
        assertThrows(ResourceNotFoundException.class, () -> {
            userService.getUserById(userId);
        });
        verify(userRepository, times(1)).findById(userId);
    }
}
```

#### 2. **Integration Testing with TestContainers**

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.transaction.annotation.Transactional;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
@AutoConfigureMockMvc
@Testcontainers
@Transactional
class UserIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private UserRepository userRepository;

    @BeforeEach
    void setUp() {
        userRepository.deleteAll();
    }

    @Test
    void shouldCreateAndRetrieveUser() throws Exception {
        // Create user
        String userJson = """
            {
                "username": "testuser",
                "email": "test@example.com",
                "age": 25
            }
            """;

        mockMvc.perform(post("/api/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(userJson))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.username").value("testuser"))
                .andExpect(jsonPath("$.email").value("test@example.com"));

        // Retrieve user
        mockMvc.perform(get("/api/users/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.username").value("testuser"));
    }
}
```

#### 3. **REST API Testing with RestAssured**

```java
import io.restassured.RestAssured;
import io.restassured.http.ContentType;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.server.LocalServerPort;
import org.springframework.test.context.ActiveProfiles;

import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.*;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
class UserApiTest {

    @LocalServerPort
    private int port;

    @BeforeEach
    void setUp() {
        RestAssured.port = port;
    }

    @Test
    void shouldCreateUser() {
        given()
            .contentType(ContentType.JSON)
            .body("""
                {
                    "username": "testuser",
                    "email": "test@example.com",
                    "age": 25
                }
                """)
        .when()
            .post("/api/users")
        .then()
            .statusCode(201)
            .body("username", equalTo("testuser"))
            .body("email", equalTo("test@example.com"))
            .body("id", notNullValue());
    }
}
```

**Testing Best Practices:**
- Write unit tests for business logic
- Use integration tests for database operations
- Use TestContainers for real database testing
- Test both positive and negative scenarios
- Follow AAA pattern (Arrange, Act, Assert)
- Use descriptive test names
- Mock external dependencies
- Aim for high code coverage (80%+)

---

## Part 9: Build & Deployment

### 🚀 CI/CD Pipeline

#### 1. **Docker Configuration**

**Dockerfile:**
```dockerfile
# Multi-stage build for smaller image size
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app

# Copy build files
COPY build.gradle settings.gradle ./
COPY gradlew ./
COPY gradle gradle

# Download dependencies
RUN ./gradlew dependencies --no-daemon

# Copy source code
COPY src ./src

# Build application
RUN ./gradlew bootJar --no-daemon

# Runtime image
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# Copy JAR from builder
COPY --from=builder /app/build/libs/*.jar app.jar

# Create non-root user
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring

# Expose port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget --quiet --tries=1 --spider http://localhost:8080/actuator/health || exit 1

# Run application
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Docker Compose:**
```yaml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - DB_URL=jdbc:postgresql://db:5432/mydb
      - DB_USERNAME=appuser
      - DB_PASSWORD=apppassword
      - JWT_SECRET=${JWT_SECRET}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_DB=mydb
      - POSTGRES_USER=appuser
      - POSTGRES_PASSWORD=apppassword
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d mydb"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  postgres_data:
```

#### 2. **GitHub Actions CI/CD**

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

env:
  JAVA_VERSION: '21'
  JAVA_DISTRIBUTION: 'temurin'

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK ${{ env.JAVA_VERSION }}
        uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: ${{ env.JAVA_DISTRIBUTION }}
          cache: 'gradle'

      - name: Run tests
        run: ./gradlew test

      - name: Generate test report
        uses: dorny/test-reporter@v1
        if: always()
        with:
          name: Test Results
          path: '**/build/test-results/test/TEST-*.xml'
          reporter: java-junit

      - name: Code coverage
        run: ./gradlew jacocoTestReport

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          file: './build/reports/jacoco/test/jacocoTestReport.xml'

  build:
    needs: test
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK ${{ env.JAVA_VERSION }}
        uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: ${{ env.JAVA_DISTRIBUTION }}
          cache: 'gradle'

      - name: Build JAR
        run: ./gradlew bootJar

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKER_USERNAME }}/myapp:latest
            ${{ secrets.DOCKER_USERNAME }}/myapp:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  security-scan:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'

      - name: Upload Trivy results to GitHub Security
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'
```

**Best Practices:**
- Use multi-stage Docker builds for smaller images
- Run security scans on dependencies
- Automated testing before deployment
- Use environment-specific configurations
- Implement health checks
- Use non-root users in containers
- Set up proper monitoring and alerting

---

## Part 10: Performance & Optimization

### ⚡ Performance Best Practices

#### 1. **Caching Strategy**

**Cache Configuration:**
```java
import org.springframework.cache.CacheManager;
import org.springframework.cache.annotation.EnableCaching;
import org.springframework.cache.caffeine.CaffeineCacheManager;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import com.github.benmanes.caffeine.cache.Caffeine;

import java.util.concurrent.TimeUnit;

@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {
        CaffeineCacheManager cacheManager = new CaffeineCacheManager();
        cacheManager.setCaffeine(Caffeine.newBuilder()
                .expireAfterWrite(10, TimeUnit.MINUTES)
                .maximumSize(1000)
                .recordStats());
        return cacheManager;
    }
}
```

**Service Layer Caching:**
```java
import org.springframework.cache.annotation.Cacheable;
import org.springframework.cache.annotation.CachePut;
import org.springframework.cache.annotation.CacheEvict;
import org.springframework.stereotype.Service;

@Service
public class UserService {

    @Cacheable(value = "users", key = "#id")
    public UserResponse getUserById(Long id) {
        // Database query will be skipped if cached
        return userRepository.findById(id)
                .map(this::toResponse)
                .orElseThrow(() -> new ResourceNotFoundException(id));
    }

    @CachePut(value = "users", key = "#result.id")
    public UserResponse updateUser(Long id, UserUpdateRequest request) {
        // Updates cache after database update
        User user = userRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException(id));
        // Update logic
        return toResponse(userRepository.save(user));
    }

    @CacheEvict(value = "users", key = "#id")
    public void deleteUser(Long id) {
        // Removes from cache when deleted
        userRepository.deleteById(id);
    }
}
```

#### 2. **Database Optimization**

**Query Optimization:**
```java
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;
import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {

    // Use JOIN FETCH to avoid N+1 queries
    @Query("SELECT u FROM User u LEFT JOIN FETCH u.roles WHERE u.id = :id")
    Optional<User> findByIdWithRoles(@Param("id") Long id);

    // Use DTO projection for specific fields
    @Query("SELECT new com.example.dto.UserSummary(u.id, u.username, u.email) FROM User u")
    List<UserSummary> findAllSummaries();

    // Add indexes to frequently queried columns
    // @Index(name = "idx_user_email", columnList = "email")
}
```

**Connection Pool Configuration:**
```properties
# application.properties
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.idle-timeout=30000
spring.datasource.hikari.connection-timeout=20000
spring.datasource.hikari.max-lifetime=1200000
```

#### 3. **Asynchronous Processing**

**Async Configuration:**
```java
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.EnableAsync;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

import java.util.concurrent.Executor;

@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean(name = "taskExecutor")
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");
        executor.setRejectedExecutionHandler(new ThreadPoolTaskExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }
}
```

**Async Service:**
```java
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

@Service
public class EmailService {

    @Async("taskExecutor")
    public void sendWelcomeEmail(String email, String username) {
        // Runs asynchronously without blocking
        try {
            // Send email logic
            Thread.sleep(2000); // Simulate slow operation
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

**Best Practices:**
- Cache frequently accessed data
- Use pagination for large datasets
- Optimize database queries with proper indexes
- Use DTO projections to reduce data transfer
- Implement connection pooling
- Use async processing for long-running tasks
- Monitor performance metrics
- Profile before optimizing

---

## Part 11: Common Pitfalls & Solutions

### ❌ Anti-Patterns to Avoid

#### 1. **N+1 Query Problem**

❌ **Problem:**
```java
// This causes N+1 queries
List<User> users = userRepository.findAll();
users.forEach(user -> {
    List<Role> roles = user.getRoles(); // Additional query for each user
});
```

✅ **Solution:**
```java
// Use JOIN FETCH
@Query("SELECT u FROM User u LEFT JOIN FETCH u.roles")
List<User> findAllWithRoles();

// Or use entity graph
@EntityGraph(attributePaths = {"roles"})
List<User> findAll();
```

#### 2. **Transactional Boundaries**

❌ **Problem:**
```java
// Multiple database calls without transaction
public void updateUserWithRoles(User user, List<Role> roles) {
    userRepository.save(user);
    roles.forEach(role -> {
        role.setUserId(user.getId());
        roleRepository.save(role); // If this fails, user is still saved
    });
}
```

✅ **Solution:**
```java
@Transactional
public void updateUserWithRoles(User user, List<Role> roles) {
    userRepository.save(user);
    roles.forEach(role -> {
        role.setUserId(user.getId());
        roleRepository.save(role);
    });
    // All or nothing - if anything fails, everything rolls back
}
```

#### 3. **Exception Swallowing**

❌ **Problem:**
```java
try {
    // Some operation
} catch (Exception e) {
    // Exception ignored - silent failure
}
```

✅ **Solution:**
```java
try {
    // Some operation
} catch (Exception e) {
    log.error("Operation failed with error: {}", e.getMessage(), e);
    throw new BusinessException("Operation failed", e);
}
```

### ✅ Best Practices Checklist

- ✅ Use environment variables for secrets
- ✅ Log all exceptions with context
- ✅ Return Optional or throw domain exceptions
- ✅ Follow Single Responsibility Principle
- ✅ Use constructor injection
- ✅ Externalize configuration
- ✅ Implement security early
- ✅ Document with OpenAPI/Swagger
- ✅ Add build/ to .gitignore
- ✅ Set up automated CI/CD
- ✅ Write tests before deploying
- ✅ Use DTOs for API layer
- ✅ Implement proper error handling
- ✅ Use connection pooling
- ✅ Add database indexes
- ✅ Implement caching where appropriate
- ✅ Use async processing for long tasks
- ✅ Monitor application health
- ✅ Use feature flags for new features
- ✅ Implement rate limiting for public APIs

---

## Part 12: Recommended Technology Stack (2026)

### Core Framework
- **Spring Boot 4.x** - Application framework
- **Java 21 LTS** - Modern Java with Virtual Threads
- **Gradle 8.x** - Build tool (or Maven)

### Database
- **PostgreSQL 16** - Primary database
- **H2** - Development/testing
- **Flyway/Liquibase** - Database migrations
- **HikariCP** - Connection pooling (included with Spring Boot)

### Security
- **Spring Security 6** - Authentication & Authorization
- **JWT (java-jwt)** - Stateless authentication
- **BCrypt** - Password encryption

### API & Documentation
- **SpringDoc OpenAPI** - API documentation
- **Swagger UI** - Interactive documentation

### Testing
- **JUnit 5** - Testing framework
- **Mockito** - Mocking framework
- **TestContainers** - Integration testing with real containers
- **RestAssured** - REST API testing
- **JaCoCo** - Code coverage

### Logging & Monitoring
- **SLF4J + Logback** - Logging
- **Spring Boot Actuator** - Application metrics
- **Prometheus** - Metrics collection
- **Grafana** - Metrics visualization (optional)

### Caching
- **Spring Cache Abstraction** - Caching interface
- **Caffeine** - In-memory cache (local)
- **Redis** - Distributed cache (optional, for microservices)

### Build & Deployment
- **Docker** - Containerization
- **Docker Compose** - Local development
- **GitHub Actions/GitLab CI** - CI/CD
- **Kubernetes** - Orchestration (optional, for large scale)

### Code Quality
- **Checkstyle** - Code style checking
- **SpotBugs** - Bug detection
- **JaCoCo** - Code coverage
- **SonarQube** - Code analysis (optional, self-hosted)

### Additional Tools
- **Lombok** - Reduce boilerplate
- **MapStruct** - Bean mapping
- **Apache Commons Lang** - Utility functions

---

## Part 13: Quick Reference

### Common Gradle Commands

```bash
# Build project
./gradlew build

# Run application
./gradlew bootRun

# Run tests
./gradlew test

# Run with specific profile
./gradlew bootRun --args='--spring.profiles.active=dev'

# Generate test report
./gradlew test jacocoTestReport

# Clean build
./gradlew clean build

# List dependencies
./gradlew dependencies
```

### Common Docker Commands

```bash
# Build image
docker build -t myapp:latest .

# Run container
docker run -p 8080:8080 myapp:latest

# Run with environment variables
docker run -p 8080:8080 \
  -e DB_URL=jdbc:postgresql://db:5432/mydb \
  -e DB_USERNAME=user \
  -e DB_PASSWORD=password \
  myapp:latest

# Run with Docker Compose
docker-compose up -d

# View logs
docker-compose logs -f

# Stop containers
docker-compose down

# Remove volumes
docker-compose down -v
```

### Database Commands

```bash
# Connect to PostgreSQL
psql -h localhost -U user -d mydb

# List tables
\dt

# Describe table
\d table_name

# Run Flyway migrations
./gradlew flywayMigrate

# Check Flyway status
./gradlew flywayInfo

# Backup database
pg_dump -U user mydb > backup.sql

# Restore database
psql -U user mydb < backup.sql
```

### Git Best Practices

```bash
# Create feature branch
git checkout -b feature/your-feature-name

# Commit changes
git add .
git commit -m "feat: add user authentication"

# Push to remote
git push origin feature/your-feature-name

# Update feature branch
git pull origin main

# Merge to main (use pull requests for team collaboration)
git checkout main
git merge feature/your-feature-name

# Delete feature branch
git branch -d feature/your-feature-name
```

---

## Conclusion

This guide provides a comprehensive foundation for building production-grade Spring Boot applications. Key takeaways:

### Essentials for Every Project
1. ✅ Clean architecture with proper layering
2. ✅ Modern Java and Spring Boot versions
3. ✅ Comprehensive input validation
4. ✅ Global exception handling
5. ✅ RESTful API design principles
6. ✅ Database with proper migrations
7. ✅ Security (authentication & authorization)
8. ✅ Configuration management
9. ✅ API documentation
10. ✅ Structured logging
11. ✅ Comprehensive testing
12. ✅ CI/CD pipeline
13. ✅ Containerization with Docker

### Implementation Strategy
- **Start with the essentials**: Don't try to implement everything at once
- **Build incrementally**: Add features as you grow comfortable with the stack
- **Test thoroughly**: Write tests as you develop, not as an afterthought
- **Document continuously**: Keep documentation in sync with code
- **Monitor production**: Set up monitoring and alerts early
- **Refactor regularly**: Keep code clean and maintainable

Remember: These are industry best practices, but adapt them to your specific project needs. Not every project needs every feature mentioned here. Focus on delivering value while maintaining code quality and security.

---

**Document Version:** 2.0
**Last Updated:** 2026-04-07
**Maintained By:** Development Team

For questions or contributions, please refer to your project's contribution guidelines.
