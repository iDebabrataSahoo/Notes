# Spring Security Interview Questions and Answers

> **Source:** [HowToDoInJava](https://howtodoinjava.com/interview-questions/spring-security-interview-questions/)  
> **Author:** Lokesh Gupta

---

## Table of Contents

- [Interview Questions on Core Concepts](#interview-questions-on-core-concepts)
  - [1. What are the core features of Spring Security?](#1-what-are-the-core-features-of-spring-security)
    - [1.1. Authentication](#11-authentication)
    - [1.2. Authorization](#12-authorization)
    - [1.3. Protection Against Exploits](#13-protection-against-exploits)
    - [1.4. Integrations](#14-integrations)
  - [2. Explain the core components of Spring Security?](#2-explain-the-core-components-of-spring-security)
    - [2.1. DelegatingFilterProxy](#21-delegatingfilterproxy)
    - [2.2. FilterChainProxy](#22-filterchainproxy)
    - [2.3. SecurityFilterChain](#23-securityfilterchain)
    - [2.4. AuthenticationManager](#24-authenticationmanager)
    - [2.5. AuthenticationProvider](#25-authenticationprovider)
  - [3. How does Spring Security handle user authentication?](#3-how-does-spring-security-handle-user-authentication)
  - [4. How does the AuthenticationManager determine the appropriate AuthenticationProvider?](#4-how-does-the-authenticationmanager-determine-the-appropriate-authenticationprovider)
  - [5. How does Spring Security handle user authorization?](#5-how-does-spring-security-handle-user-authorization)
  - [6. What is PasswordEncoder? What is the default encoder?](#6-what-is-passwordencoder-what-is-the-default-encoder)
    - [Implement the PasswordEncoder interface](#implement-the-passwordencoder-interface)
    - [Configure CustomPasswordEncoder](#configure-custompasswordencoder)
- [Interview Questions on Implementing Spring Security](#interview-questions-on-implementing-spring-security)
  - [7. How to enable Spring security in a non-Spring boot application?](#7-how-to-enable-spring-security-in-a-non-spring-boot-application)
    - [Java-based Configuration With AbstractSecurityWebApplicationInitializer](#java-based-configuration-with-abstractsecuritywebapplicationinitializer)
    - [XML Based Configuration](#xml-based-configuration)
  - [8. How to enable Spring security in a Spring boot application?](#8-how-to-enable-spring-security-in-a-spring-boot-application)
  - [9. What is the purpose of the @EnableWebSecurity in Spring Security?](#9-what-is-the-purpose-of-the-enablewebsecurity-in-spring-security)
  - [10. What is the difference between Role and Authority in Spring Security?](#10-what-is-the-difference-between-role-and-authority-in-spring-security)
  - [11. How to implement method security using annotations?](#11-how-to-implement-method-security-using-annotations)
- [Interview Questions on Advance Configurations](#interview-questions-on-advance-configurations)
  - [12. What is Basic Authentication? How to implement it?](#12-what-is-basic-authentication-how-to-implement-it)
  - [13. What is JWT Authentication? How to implement it?](#13-what-is-jwt-authentication-how-to-implement-it)
  - [14. How to implement OAuth2 Security?](#14-how-to-implement-oauth2-security)
    - [Authorization Server](#authorization-server)
    - [Resource Server](#resource-server)
  - [15. What is CSRF protection in Spring Security? How to implement it?](#15-what-is-csrf-protection-in-spring-security-how-to-implement-it)
  - [16. What is CORS and how is it handled in Spring Security?](#16-what-is-cors-and-how-is-it-handled-in-spring-security)
    - [Global Configuration](#global-configuration)
    - [Handler Method-Specific Configuration](#handler-method-specific-configuration)
  - [17. Explain session-based authentication?](#17-explain-session-based-authentication)
  - [18. How to prevent brute-force attacks?](#18-how-to-prevent-brute-force-attacks)
  - [19. How to handle Logout in Spring Security?](#19-how-to-handle-logout-in-spring-security)
- [Interview Questions on Real Life Use-cases](#interview-questions-on-real-life-use-cases)
  - [20. How to support multiple password encoders during migrations?](#20-how-to-support-multiple-password-encoders-during-migrations)
  - [21. Best practices for securing a REST-API?](#21-best-practices-for-securing-a-rest-api)
  - [22. How does Spring Security work with Mobile App Security?](#22-how-does-spring-security-work-with-mobile-app-security)
- [Conclusion](#conclusion)

---

## Interview Questions on Core Concepts

### 1. What are the core features of Spring Security?

This interview preparation guide discusses commonly asked Spring Security interview questions. The two most prominent features offered by Spring Security are **authentication** and **authorization**. These features play a crucial role in ensuring the security of an application. However, Spring Security goes beyond authentication and authorization and offers additional capabilities to protect against exploits and integrate with other frameworks.

#### 1.1. Authentication
Authentication is the process of validating the identity of a user who is attempting to access the application. Spring Security provides multiple authentication methodologies (form-based authentication, HTTP basic authentication, OAuth2, Siteminder, OpenID Connect, LDAP, JDBC, etc.), allowing an application to authenticate users using various approaches. It also supports customization, enabling the implementation of custom authentication mechanisms when the default options do not meet the requirements.

#### 1.2. Authorization
Authorization is the process of granting permissions or rights to authenticated users or entities. Once a user or entity is successfully authenticated, authorization determines what actions or resources they are allowed to access within an application. Spring Security provides developers with various approaches to implement authorization and control user access:
- **Web URL-based Authorization:** Access control can be enforced based on specific URLs or URL patterns, regulating which users can access certain resources.
- **Method-level Authorization:** Even methods within Java Beans can be access-controlled if required, providing fine-grained authorization at the method level.
- **Domain Instance-level Authorization:** Spring Security offers the ability to control access to specific domain instances, allowing authorization based on the ownership or association of certain entities.

#### 1.3. Protection Against Exploits
Spring Security provides several features to protect against common web application security vulnerabilities:
- **Cross-Site Request Forgery (CSRF) protection:** Spring Security automatically adds CSRF tokens to forms and AJAX requests, preventing CSRF attacks.
- **Cross-Site Scripting (XSS) protection:** Spring Security supports output encoding and provides utilities to prevent XSS attacks by sanitizing user input.
- **Click-jacking protection:** Spring Security includes `X-Frame-Options` support to prevent click-jacking attacks.

#### 1.4. Integrations
Spring Security seamlessly integrates with other frameworks and libraries:
- **Spring MVC:** Integrates with Spring MVC to provide seamless security features for web applications (handling requests, authentication, authorization, and protection against vulnerabilities).
- **Spring Data:** Enables referring to the current user within queries so data can be easily accessed and filtered based on authentication and authorization rules.
- **Jackson:** Enables efficient serialization and deserialization of Spring Security-related classes (useful when working with distributed sessions or Spring Session).
- **Cryptography:** Integrates with various cryptographic libraries and algorithms for password hashing, encryption, and secure transmission of sensitive information.

---

### 2. Explain the core components of Spring Security?

Several core components play a vital role in providing security features for Java applications:

#### 2.1. DelegatingFilterProxy
The `DelegatingFilterProxy` is a special Servlet Filter provided by Spring Framework. It acts as an entry point for handling security-related requests. When a request is received, the `DelegatingFilterProxy` delegates the request to the Spring `FilterChainProxy` bean (`springSecurityFilterChain`) for further processing.

#### 2.2. FilterChainProxy
The `FilterChainProxy` determines which filters to apply based on the incoming request’s URL pattern and the defined security configuration. It evaluates the request against the configured security rules and selects the appropriate filter chain. When using `@EnableWebSecurity`, the `FilterChainProxy` is automatically created as a bean.

#### 2.3. SecurityFilterChain
When a request is received, the `FilterChainProxy` locates the corresponding `SecurityFilterChain` and executes the list of filters within that chain. 

Important security filters in Spring Security include:
- `UsernamePasswordAuthenticationFilter`: Handles form-based authentication by intercepting login requests.
- `BasicAuthenticationFilter`: Handles HTTP Basic Authentication.
- `RememberMeAuthenticationFilter`: Enables Remember-Me functionality using a persistent token stored in a cookie.
- `LogoutFilter`: Handles the logout process (invalidates session, clears authentication details, redirects).
- `ExceptionTranslationFilter`: Catches authentication or access exceptions and translates them into responses (e.g., redirecting to login page or returning 403 Forbidden).

#### 2.4. AuthenticationManager
The `AuthenticationManager` is responsible for authenticating users. It has a single method:
```java
Authentication authenticate(Authentication authentication) throws AuthenticationException;
```
It validates the provided credentials (with the help of an appropriate `AuthenticationProvider`) and returns an authenticated `Authentication` object if successful. Spring Security provides a default implementation called `ProviderManager`.

#### 2.5. AuthenticationProvider
The `AuthenticationProvider` is responsible for authenticating a specific type of credentials or authentication mechanism against a particular source (such as a database, LDAP, or external service). When multiple authentication mechanisms are used, multiple `AuthenticationProvider` instances can be configured.

---

### 3. How does Spring Security handle user authentication?

At a high level, form-login-based authentication follows these steps:
1. The user attempts to access a secured resource or initiates a login request.
2. The request is intercepted by `UsernamePasswordAuthenticationFilter` (called for requests made to `/login`).
3. `UsernamePasswordAuthenticationFilter` extracts the username and password and creates an `Authentication` object (instance of `UsernamePasswordAuthenticationToken`).
4. The `Authentication` object is passed to the `AuthenticationManager`.
5. `AuthenticationManager` delegates authentication to one or more `AuthenticationProvider`s.
6. `AuthenticationProvider` verifies credentials using a `UserDetailsService` bean via `loadUserByUsername(username)` which returns a `UserDetails` object. If no user is found, `UsernameNotFoundException` is thrown.
7. If successful, an authenticated `Authentication` object is returned to `AuthenticationManager`.
8. `AuthenticationManager` stores the authenticated `Authentication` object in the `SecurityContext`.
9. `SecurityContext` is stored in a `ThreadLocal` (via `SecurityContextHolder`), making it accessible throughout the application.
10. The user is granted access to the requested resource.

---

### 4. How does the AuthenticationManager determine the appropriate AuthenticationProvider?

During authentication, `AuthenticationManager` loops through each registered `AuthenticationProvider` and calls their `supports(Class<?> authentication)` method:

```java
public Authentication authenticate(Authentication authentication) throws AuthenticationException {
    Class<? extends Authentication> toTest = authentication.getClass();
    for (AuthenticationProvider provider : getProviders()) {
        if (!provider.supports(toTest)) {
            continue;
        }
        // Perform authentication using the provider
    }
}
```

Once a supporting `AuthenticationProvider` is found, the `AuthenticationManager` calls its `authenticate(Authentication authentication)` method to execute the authentication logic.

---

### 5. How does Spring Security handle user authorization?

Overview of the authorization process:
1. Once authenticated, the request proceeds to the authorization phase where `FilterChainProxy` invokes the appropriate authorization filter (`AuthorizationFilter`).
2. `AuthorizationFilter` retrieves the `Authentication` object from `SecurityContextHolder` and delegates to `AuthorizationManager`.
3. `AuthorizationFilter` constructs a `Supplier` object containing the `Authentication` object and HTTP request, passing it to `RequestMatcherDelegatingAuthorizationManager`'s `check()` method.
4. `RequestMatcherDelegatingAuthorizationManager` evaluates the `Supplier` against configured `RequestMatcher` instances to check access rules.
5. `check()` returns an `AuthorizationDecision` object.
   - If `false`, access is denied (throwing a 403 Access Denied exception).
   - If `true`, the filter chain continues executing until it reaches `DispatcherServlet`.

---

### 6. What is PasswordEncoder? What is the default encoder?

`PasswordEncoder` is an interface used for encoding and verifying passwords using methods `encode()` and `matches()`. It applies a one-way hashing algorithm to securely store passwords.

The default password encoder in Spring Security is `BCryptPasswordEncoder`. BCrypt incorporates salting and cost factors to protect against brute-force attacks.

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

#### Implement the PasswordEncoder interface
```java
public class CustomPasswordEncoder implements PasswordEncoder {
    @Override
    public String encode(CharSequence rawPassword) {
        // Implement password encoding logic
        return encodedPassword;
    }

    @Override
    public boolean matches(CharSequence rawPassword, String encodedPassword) {
        // Implement password verification logic
        return isMatch;
    }
}
```

#### Configure CustomPasswordEncoder
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new CustomPasswordEncoder();
    }
}
```

---

## Interview Questions on Implementing Spring Security

### 7. How to enable Spring security in a non-Spring boot application?

Two standard methods can be used:

#### Java-based Configuration With AbstractSecurityWebApplicationInitializer
Extend `AbstractSecurityWebApplicationInitializer` to register the `DelegatingFilterProxy` with `springSecurityFilterChain`:

```java
public class SpringSecurityInitializer extends AbstractSecurityWebApplicationInitializer {
    public SpringSecurityInitializer() {
        super(SecurityConfig.class);
    }
}
```

#### XML Based Configuration
Define `DelegatingFilterProxy` in `web.xml`:

```xml
<filter>
    <filter-name>springSecurityFilterChain</filter-name>
    <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
</filter>
<filter-mapping>
    <filter-name>springSecurityFilterChain</filter-name>
    <url-pattern>/*</url-pattern>
    <dispatcher>ERROR</dispatcher>
    <dispatcher>REQUEST</dispatcher>
</filter-mapping>
```

---

### 8. How to enable Spring security in a Spring boot application?

In Spring Boot, add the `spring-boot-starter-security` dependency to `pom.xml` (or `build.gradle`). Auto-configuration takes effect automatically.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

---

### 9. What is the purpose of the @EnableWebSecurity in Spring Security?

`@EnableWebSecurity` is used to enable web security configuration in an application.

In non-Spring Boot applications, it implicitly:
- Creates the Spring Security filter chain.
- Configures the security context.

In Spring Boot applications, `@EnableWebSecurity` is optional (due to `WebSecurityEnablerConfiguration`). However, adding `@EnableWebSecurity` overrides the default auto-configuration with custom configuration.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public WebSecurityCustomizer webSecurityCustomizer() {
        return (web) -> web.ignoring().requestMatchers("/resources/**");
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests()
            .requestMatchers("/public/**").permitAll()
            .anyRequest().hasRole("USER")
            .and()
            .formLogin().permitAll();
        return http.build();
    }
}
```

---

### 10. What is the difference between Role and Authority in Spring Security?

- **Role:** Represents a broad category or group of permissions (e.g., `ADMIN`, `USER`, `MANAGER`). Roles are typically used for high-level access control.
- **Authority:** Represents a specific, fine-grained permission or privilege (e.g., `READ_DATA`, `WRITE_DATA`, `DELETE_DATA`). Authorities can be assigned directly to users or granted through roles.

---

### 11. How to implement method security using annotations?

Annotate a `@Configuration` class with `@EnableMethodSecurity`:

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {
    // ...
}
```

Then apply annotations like `@PreAuthorize`, `@PostAuthorize`, `@Secured`, `@PreFilter`, or `@PostFilter` on methods:

```java
@PreAuthorize("hasRole('ADMIN')")
public void deleteProduct(Long productId) {
    // Method logic for deleting a product
}
```

---

## Interview Questions on Advance Configurations

### 12. What is Basic Authentication? How to implement it?

Basic Authentication transmits credentials in HTTP headers in the format `username:password` encoded in Base64 within the `Authorization` header.

To enable HTTP Basic Authentication in Spring Security:

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests()
        .anyRequest().authenticated()
        .and()
        .httpBasic();
    return http.build();
}
```

---

### 13. What is JWT Authentication? How to implement it?

JWT (JSON Web Token) authentication uses signed JSON tokens for stateless authentication, eliminating the need for server-side session storage.

Implementation steps:
1. Include dependencies: `spring-security-jwt` and a library like `jjwt`.
2. Implement a JWT Token Provider: Generates, signs, parses, and validates JWTs.
3. Implement a JWT Authentication Filter: Intercepts requests, extracts the JWT from the `Authorization` header, and validates it.
4. Register the filter in Spring Security filter chain.
5. Implement `UserDetailsService` to fetch user details associated with the token.

---

### 14. How to implement OAuth2 Security?

OAuth2 involves an **Authorization Server** (authenticates users and issues tokens) and a **Resource Server** (hosts protected resources).

#### Authorization Server
```java
@Configuration
@EnableAuthorizationServer
public class OAuth2AuthorizationServer extends AuthorizationServerConfigurerAdapter {
    @Autowired
    private BCryptPasswordEncoder passwordEncoder;

    @Override
    public void configure(AuthorizationServerSecurityConfigurer security) throws Exception {
        security.tokenKeyAccess("permitAll()")
                .checkTokenAccess("isAuthenticated()")
                .allowFormAuthenticationForClients();
    }

    @Override
    public void configure(ClientDetailsServiceConfigurer clients) throws Exception {
        clients.inMemory()
               .withClient("client-id")
               .secret("client-secret")
               .authorizedGrantTypes("authorization_code", "password", "refresh_token")
               .scopes("read", "write")
               .accessTokenValiditySeconds(3600)
               .refreshTokenValiditySeconds(86400);
    }
}
```

#### Resource Server
```java
@Configuration
@EnableResourceServer
public class OAuth2ResourceServerConfig extends ResourceServerConfigurerAdapter {
    @Override
    public void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
            .antMatchers("/api/public/**").permitAll()
            .antMatchers("/api/private/**").authenticated();
    }

    @Bean
    public ResourceServerTokenServices tokenService() {
        RemoteTokenServices tokenServices = new RemoteTokenServices();
        tokenServices.setClientId("client-id");
        tokenServices.setClientSecret("client-secret");
        tokenServices.setCheckTokenEndpointUrl("http://localhost:8080/oauth/check_token");
        return tokenServices;
    }
}
```

---

### 15. What is CSRF protection in Spring Security? How to implement it?

CSRF (Cross-Site Request Forgery) protection guards against attacks where unauthorized commands are submitted from a user that the web application trusts.

Spring Security enables CSRF protection by default. To customize CSRF token handling (e.g. for single-page applications):

```java
@Configuration
public class SecurityWithCsrfCookieConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.csrf()
            .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse());
        return http.build();
    }
}
```

---

### 16. What is CORS and how is it handled in Spring Security?

CORS (Cross-Origin Resource Sharing) controls cross-domain HTTP requests.

#### Global Configuration
```java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowCredentials(true);
    config.addAllowedHeader("*");
    config.addAllowedMethod("*");
    config.addAllowedOrigin("http://localhost:8081");

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", config);
    return source;
}
```

#### Handler Method-Specific Configuration
```java
@RestController
public class MyController {
    @GetMapping("/api/resource")
    @CrossOrigin(origins = "http://example.com", methods = {RequestMethod.GET, RequestMethod.POST})
    public String getResource() {
        return "resource";
    }
}
```

---

### 17. Explain session-based authentication?

Session-based authentication uses HTTP sessions and cookies to maintain state:
1. User submits valid credentials.
2. Server creates a session and stores a unique Session ID.
3. Server returns the Session ID to client in a cookie (`JSESSIONID`).
4. Client automatically sends cookie on subsequent requests.
5. Server validates Session ID to authenticate request.
6. Session expires after a set timeout or upon user logout.

---

### 18. How to prevent brute-force attacks?

- **Account Lockouts:** Lock user accounts temporarily after a set threshold of failed login attempts.
- **Rate Limiting:** Restrict the number of login requests per IP/user within a timeframe.
- **CAPTCHA / reCAPTCHA:** Challenge automated scripts on login forms.
- **Two-Factor Authentication (2FA):** Require a secondary verification code in addition to credentials.

---

### 19. How to handle Logout in Spring Security?

In session-based authentication, logout destroys the session object and clears cookies:

```java
http.logout()
    .invalidateHttpSession(true)
    .deleteCookies("JSESSIONID")
    .logoutSuccessUrl("/login?logout")
    .permitAll();
```

---

## Interview Questions on Real Life Use-cases

### 20. How to support multiple password encoders during migrations?

Use `DelegatingPasswordEncoder`:

```java
@Bean
public PasswordEncoder passwordEncoder() {
    Map<String, PasswordEncoder> encoders = new HashMap<>();
    encoders.put("bcrypt", new BCryptPasswordEncoder());
    encoders.put("custom", new CustomPasswordEncoder());
    return new DelegatingPasswordEncoder("bcrypt", encoders);
}
```

Spring Security prefix-encodes stored hashes (e.g., `{bcrypt}...` or `{custom}...`) and routes verification to the matching encoder.

---

### 21. Best practices for securing a REST-API?

- **Authentication:** Use stateless token-based authentication (JWT, OAuth2).
- **Authorization:** Enforce fine-grained access control using `@PreAuthorize` or `@RolesAllowed`.
- **Secure Transport:** Require HTTPS for all endpoints.
- **Input Validation & Sanitization:** Mitigate SQL injection and XSS vulnerabilities.
- **Rate Limiting:** Protect endpoints against DoS abuse.
- **Logging & Auditing:** Record security events for troubleshooting and security monitoring.

---

### 22. How does Spring Security work with Mobile App Security?

Spring Security works seamlessly with mobile apps using stateless token-based authentication (e.g., JWT or OAuth2 bearer tokens). The mobile client authenticates once, receives a token, and supplies the token in the `Authorization: Bearer <token>` header for subsequent requests.

---

## Conclusion

This guide covers core concepts, configuration patterns, advanced security features, and real-world practices for Spring Security interview preparation.
