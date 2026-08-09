# Master Spring Security Interviews — 30 Questions in One Shot

> **Source Video**: [Master Spring Security Interviews — 30 Questions in One Shot !](https://www.youtube.com/watch?v=PHge4bdQ7bU)  
> **Channel**: The Curious Coder  
> **Topic**: Spring Security, Spring Boot 3, JWT, OAuth 2.0, Architecture, CSRF, & Authorization  

---

## 📌 Video Overview & Timestamps

| Timestamp | Topic Module | Key Focus Areas |
| :--- | :--- | :--- |
| **00:00** | **Introduction** | Video overview, target audience & roadmap |
| **01:06** | **Module 1: Generic Spring Security** | Basics, Defaults, Authentication vs Authorization, Stateful vs Stateless |
| **08:27** | **Module 2: JWT (JSON Web Token)** | Structure, Statelessness, Signing (HS256 vs RS256), Expiration & Revocation |
| **14:08** | **Module 3: Authorization** | Roles vs Authorities, `hasRole` vs `hasAuthority`, Method Security (`@PreAuthorize`) |
| **17:57** | **Module 4: OAuth 2.0 & OIDC** | Roles, Grants, Authorization Code Flow with PKCE, Scopes & State parameter |
| **24:33** | **Module 5: Spring Security Architecture** | `SecurityFilterChain`, `AuthenticationManager`, `UserDetailsService`, `SecurityContextHolder` |
| **28:58** | **Module 6: CSRF Protection** | CSRF mechanism, Synchronizer Token Pattern, Spring Security 6 SPA setup |

---

## 🔹 Module 1: Generic Spring Security Questions (01:06)

### Q1. What is Spring Security and why is it used in Spring Boot applications?
**Answer:**
Spring Security is a powerful, highly customizable authentication and access-control framework for Java applications. It is the de-facto standard for securing Spring-based applications.

**Key Features:**
*   Comprehensive and extensible support for both **Authentication** and **Authorization**.
*   Protection against common attacks like **CSRF**, **Session Fixation**, **SQL Injection**, and **XSS**.
*   Seamless integration with **Spring MVC**, **Spring Boot**, **OAuth 2.0**, **SAML**, and **JWT**.

---

### Q2. What is the difference between Authentication and Authorization?
**Answer:**

```
   [ User Request ] 
          │
          ▼
   ┌───────────────┐
   │ Authentication│ ──> "Who are you?" (Credentials check)
   └───────┬───────┘
           │ (Valid User)
           ▼
   ┌───────────────┐
   │ Authorization │ ──> "What are you allowed to do?" (Permissions check)
   └───────────────┘
```

| Feature | Authentication | Authorization |
| :--- | :--- | :--- |
| **Definition** | Process of verifying identity | Process of verifying resource access permissions |
| **Question** | "Who are you?" | "Are you allowed to access this resource?" |
| **Input** | Username/Password, OTP, JWT, Biometrics | Roles (`ROLE_ADMIN`), Authorities (`READ_PRIVILEGE`) |
| **Failure Code** | `401 Unauthorized` | `403 Forbidden` |

---

### Q3. How does Spring Security work by default when added to a Spring Boot project?
**Answer:**
When adding `spring-boot-starter-security` to your `pom.xml` / `build.gradle`:
1.  **Auto-Configuration**: Spring Boot activates `SecurityAutoConfiguration`.
2.  **Default User**: Creates an in-memory user with username `user` and auto-generated password logged to the console at startup (`Using generated security password: ...`).
3.  **Secures All Endpoints**: Protects every HTTP endpoint by requiring basic/form authentication.
4.  **Security Filter Chain**: Inserts a default `SecurityFilterChain` bean into the Servlet container.

---

### Q4. What is the difference between Stateful and Stateless Authentication?
**Answer:**

*   **Stateful (Session-based)**:
    *   Server creates an HTTP Session (`JSESSIONID`) stored in memory or Redis after user logs in.
    *   Client sends `JSESSIONID` cookie in subsequent requests.
    *   *Pros*: Easy token revocation/logout.
    *   *Cons*: Difficult to scale horizontally without sticky sessions or distributed session store.
*   **Stateless (Token-based e.g., JWT)**:
    *   Server does not keep any session state.
    *   Client sends a signed self-contained token (e.g., in `Authorization: Bearer <token>` header).
    *   *Pros*: Highly scalable, ideal for Microservices and REST APIs.
    *   *Cons*: Token revocation before expiration requires extra mechanism (blacklisting/Redis).

---

### Q5. What is the difference between HttpBasic and Form-Based Authentication?
**Answer:**

*   **HTTP Basic Authentication**:
    *   Sends credentials as `Base64(username:password)` in the `Authorization` header with every request.
    *   No custom login UI required; browser pops up a native dialog.
    *   Stateless by default, but credentials sent with every request (must use HTTPS).
*   **Form-Based Authentication**:
    *   Redirects unauthenticated users to an HTML `/login` form.
    *   Submits credentials via `POST /login` form payload.
    *   Creates a session on successful authentication and sets a session cookie.

---

## 🔹 Module 2: JWT (JSON Web Token) Questions (08:27)

### Q6. What is JWT and what are its three main components?
**Answer:**
JWT (JSON Web Token) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object.

**Format:** `header.payload.signature`

1.  **Header**: Specifies token type (`JWT`) and signing algorithm (e.g., `HS256`, `RS256`).
2.  **Payload**: Contains claims (statements about an entity, e.g., `sub`, `exp`, `iat`, user roles).
3.  **Signature**: Generated by signing the encoded header + payload using a secret key or private key.

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhbGljZSIsImV4cCI6MTcxMjM0NTY3OH0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
└─────────┬─────────┘ └─────────────────┬─────────────────┘ └──────────────────┬──────────────────┘
        Header                       Payload                            Signature
```

---

### Q7. Why is JWT widely used for stateless microservices architecture?
**Answer:**
1.  **No Server-Side State**: Microservices do not need to share session databases (e.g., Redis) just to authenticate users.
2.  **Decentralized Verification**: Any service possessing the public key or shared secret can independently verify the token signature and inspect user claims without making a network call to the Auth Server.
3.  **Cross-Domain/CORS Friendly**: Tokens sent via headers avoid cross-site cookie restrictions.

---

### Q8. How do you implement a custom JWT Authentication Filter in Spring Security?
**Answer:**
Extend `OncePerRequestFilter`, extract the token from the `Authorization: Bearer <token>` header, validate it, load user details, and populate `SecurityContextHolder`.

```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    @Autowired
    private JwtUtils jwtUtils;
    @Autowired
    private CustomUserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                    HttpServletResponse response, 
                                    FilterChain filterChain) throws ServletException, IOException {
        
        String authHeader = request.getHeader("Authorization");
        if (authHeader != null && authHeader.startsWith("Bearer ")) {
            String jwt = authHeader.substring(7);
            if (jwtUtils.validateToken(jwt)) {
                String username = jwtUtils.getUsernameFromToken(jwt);
                UserDetails userDetails = userDetailsService.loadUserByUsername(username);
                
                UsernamePasswordAuthenticationToken authentication =
                        new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
                authentication.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));

                SecurityContextHolder.getContext().setAuthentication(authentication);
            }
        }
        filterChain.doFilter(request, response);
    }
}
```

---

### Q9. What is the difference between Symmetric (HS256) and Asymmetric (RS256) signing algorithms in JWT?
**Answer:**

*   **Symmetric (HS256)**:
    *   Uses a **single shared secret key** for both signing and verifying tokens.
    *   *Use case*: Single monolithic backend or internal microservices where all services share access to the secret key securely.
*   **Asymmetric (RS256 / ES256)**:
    *   Uses a **Public/Private Key pair**.
    *   Authorization Server signs token using **Private Key**; Resource Servers verify token using **Public Key**.
    *   *Use case*: Multi-service/Third-party architectures where services should verify tokens without being able to issue them.

---

### Q10. How do you handle JWT Token Expiration and Token Revocation/Blacklisting?
**Answer:**
*   **Token Expiration (`exp` claim)**: Keep Access Tokens short-lived (e.g., 15 minutes) and issue long-lived Refresh Tokens (e.g., 7 days) stored securely.
*   **Revocation / Blacklisting**:
    *   Since JWTs are stateless, immediate server-side revocation requires keeping a **blacklist** of revoked token JTI (JWT ID) in Redis with an TTL matching token expiration.
    *   Alternatively, maintain a `tokenVersion` or `passwordChangedAt` timestamp in DB and compare against claims in JWT.

---

## 🔹 Module 3: Authorization (Roles & Permissions) Questions (14:08)

### Q11. What is the difference between Roles and Granted Authorities in Spring Security?
**Answer:**
*   **GrantedAuthority**: Represents an individual granular permission or capability (e.g., `OP_READ_USER`, `OP_DELETE_ORDER`).
*   **Role**: A container/grouping of multiple authorities (e.g., `ROLE_ADMIN`, `ROLE_CUSTOMER`).
*   *Convention*: In Spring Security, a Role is simply a `GrantedAuthority` whose string value starts with the prefix `ROLE_`.

---

### Q12. What is the difference between `hasRole()` and `hasAuthority()`?
**Answer:**

```java
// Spring Security automatically prepends "ROLE_" for hasRole:
.requestMatchers("/admin/**").hasRole("ADMIN") 
// Looks for authority: "ROLE_ADMIN"

// hasAuthority expects the exact string match:
.requestMatchers("/admin/**").hasAuthority("ROLE_ADMIN") 
.requestMatchers("/api/read").hasAuthority("READ_PRIVILEGE")
```

| Method | Automatic `ROLE_` Prefix? | Input Example | Target Authority Checked |
| :--- | :--- | :--- | :--- |
| `hasRole("ADMIN")` | **Yes** | `"ADMIN"` | `"ROLE_ADMIN"` |
| `hasAuthority("ROLE_ADMIN")` | **No** | `"ROLE_ADMIN"` | `"ROLE_ADMIN"` |
| `hasAuthority("READ_DATA")` | **No** | `"READ_DATA"` | `"READ_DATA"` |

---

### Q13. How do `@PreAuthorize` and `@PostAuthorize` work in method-level security?
**Answer:**
Enable using `@EnableMethodSecurity` (Spring Boot 3 / Spring Security 6):

*   **`@PreAuthorize`**: Evaluates SpEL expression **before** method execution. If evaluation fails, method is not invoked (`403 Forbidden`).
    ```java
    @PreAuthorize("hasRole('ADMIN') or #username == authentication.name")
    public UserProfile getUserProfile(String username) { ... }
    ```
*   **`@PostAuthorize`**: Evaluates SpEL expression **after** method completes. Can inspect return object (`returnObject`).
    ```java
    @PostAuthorize("returnObject.owner == authentication.name")
    public Document getDocument(Long id) { ... }
    ```

---

### Q14. Compare `@Secured`, `@RolesAllowed`, and `@PreAuthorize`.
**Answer:**

| Annotation | Origin | Supports SpEL expressions? | Example |
| :--- | :--- | :--- | :--- |
| `@Secured` | Spring Legacy | ❌ No | `@Secured("ROLE_ADMIN")` |
| `@RolesAllowed` | JSR-250 (Java EE) | ❌ No | `@RolesAllowed("ROLE_ADMIN")` |
| `@PreAuthorize` | Spring Expression Language | **✅ Yes (Highly flexible)** | `@PreAuthorize("hasAuthority('WRITE') and #id > 10")` |

---

### Q15. How do you implement dynamic/database-driven permissions in Spring Security?
**Answer:**
1.  Map Database roles & permissions to `GrantedAuthority` inside `UserDetailsService.loadUserByUsername()`:
    ```java
    List<GrantedAuthority> authorities = user.getRoles().stream()
        .flatMap(role -> role.getPermissions().stream())
        .map(perm -> new SimpleGrantedAuthority(perm.getName()))
        .collect(Collectors.toList());
    ```
2.  Use custom permission evaluators implementing `PermissionEvaluator` interface for dynamic checks `@PreAuthorize("hasPermission(#targetId, 'TargetType', 'READ')")`.

---

## 🔹 Module 4: OAuth 2.0 & OpenID Connect (OIDC) Questions (17:57)

### Q16. What is OAuth 2.0 and how does it differ from Authentication?
**Answer:**
*   **OAuth 2.0**: An **Authorization framework** that enables a third-party application to obtain limited access to an HTTP service on behalf of a resource owner.
*   **Authentication (OIDC)**: OAuth 2.0 is *not* an authentication protocol by itself. **OpenID Connect (OIDC)** is an identity layer built on top of OAuth 2.0 to provide user authentication via **ID Tokens**.

---

### Q17. What are the key Roles defined in OAuth 2.0?
**Answer:**
1.  **Resource Owner**: The user who owns the data and authorizes access.
2.  **Client**: The application requesting access to the user's account.
3.  **Authorization Server**: Server issuing access tokens after authenticating the Resource Owner (e.g., Keycloak, Auth0, Okta).
4.  **Resource Server**: Server hosting protected API resources (accepts Access Tokens).

---

### Q18. What is the difference between Access Token, Refresh Token, and ID Token?
**Answer:**

| Token Type | Protocol | Purpose | Intended Recipient |
| :--- | :--- | :--- | :--- |
| **Access Token** | OAuth 2.0 | Authorize requests to access API resources | Resource Server |
| **Refresh Token** | OAuth 2.0 | Obtain a new Access Token when expired | Authorization Server |
| **ID Token** | OIDC | Prove user authentication & pass user profile claims | Client Application |

---

### Q19. Explain OAuth 2.0 Authorization Code Grant Flow with PKCE.
**Answer:**
Proof Key for Code Exchange (PKCE) prevents authorization code interception attacks (essential for Single Page Apps & Mobile Apps).

```
 ┌────────┐           ┌──────────────────┐           ┌──────────────────────┐
 │ Client │           │  Auth Server     │           │   Resource Server    │
 └───┬────┘           └────────┬─────────┘           └──────────┬───────────┘
     │ 1. Redirect with Code Challenge  │                               │
     ├────────────────────────►│                               │
     │ 2. Authenticate & Grant Code │                               │
     │◄────────────────────────┤                               │
     │ 3. Exchange Code + Code Verifier                         │
     ├────────────────────────►│                               │
     │ 4. Verify & Return Access Token                         │
     │◄────────────────────────┤                               │
     │ 5. Call API with Bearer Access Token                     │
     ├─────────────────────────────────────────────────────────►│
```

---

### Q20. What are Scopes and how does the `state` parameter protect against CSRF in OAuth 2.0?
**Answer:**
*   **Scopes**: Define the specific boundaries of access requested by the client (e.g., `scope=read:user write:orders`).
*   **State Parameter**: A unique, unguessable string generated by the Client and sent in the authorization request. The Auth Server returns this exact state in the redirect callback. The Client verifies it matches the original request, preventing **CSRF login attacks**.

---

## 🔹 Module 5: Spring Security Architecture Questions (24:33)

### Q21. What is `SecurityFilterChain` and how does request processing work?
**Answer:**
`SecurityFilterChain` defines a list of Spring Security filters processed in sequential order for incoming HTTP requests.

```
 [ HTTP Request ] ──► [ DelegatingFilterProxy ] ──► [ FilterChainProxy ]
                                                            │
                                  ┌─────────────────────────┴─────────────────────────┐
                                  ▼                                                   ▼
                     [ UsernamePasswordAuthenticationFilter ] ──► [ BearerTokenAuthenticationFilter ]
                                                                                      │
                                                                                      ▼
                                                                           [ FilterSecurityInterceptor ]
                                                                                      │
                                                                                      ▼
                                                                             [ Controller Endpoint ]
```

In Spring Security 6 / Spring Boot 3, configuration uses a `@Bean` returning `SecurityFilterChain`:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .sessionManagement(sess -> sess.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
        return http.build();
    }
}
```

---

### Q22. What is `DelegatingFilterProxy` and `FilterChainProxy`?
**Answer:**
*   **`DelegatingFilterProxy`**: A standard Servlet Filter registered in the Servlet container (Tomcat) that bridges standard Servlet lifecycle to Spring ApplicationContext Spring Beans.
*   **`FilterChainProxy`**: A Spring Bean managed inside Spring container that holds one or more `SecurityFilterChain` instances and delegates incoming requests to the appropriate security filters based on request matching.

---

### Q23. How do `AuthenticationManager`, `AuthenticationProvider`, and `ProviderManager` interact?
**Answer:**

```
                  ┌──────────────────────┐
                  │ AuthenticationManager│ (Interface)
                  └──────────┬───────────┘
                             │ Implementation
                             ▼
                  ┌──────────────────────┐
                  │   ProviderManager    │
                  └──────────┬───────────┘
                             │ Delegates to list of providers
       ┌─────────────────────┼─────────────────────┐
       ▼                     ▼                     ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│DaoAuthProv   │      │JwtAuthProv   │      │LdapAuthProv  │
└──────────────┘      └──────────────┘      └──────────────┘
```

1.  **`AuthenticationManager`**: Primary API interface for executing authentication (`authenticate(Authentication)`).
2.  **`ProviderManager`**: Default implementation of `AuthenticationManager`. Iterates through configured `AuthenticationProvider` instances.
3.  **`AuthenticationProvider`**: Performs actual validation logic (e.g., `DaoAuthenticationProvider` checks DB passwords; `JwtAuthenticationProvider` validates JWT signatures).

---

### Q24. What is `UserDetailsService` and `UserDetails`?
**Answer:**
*   **`UserDetails`**: Core interface providing user information (username, password, granted authorities, account non-expired, non-locked, etc.).
*   **`UserDetailsService`**: Functional interface with a single method:
    ```java
    public interface UserDetailsService {
        UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
    }
    ```
    It retrieves user credentials from DB, LDAP, or external sources during authentication.

---

### Q25. What is `SecurityContextHolder` and `SecurityContext`?
**Answer:**
*   **`SecurityContext`**: Holds the currently authenticated `Authentication` object.
*   **`SecurityContextHolder`**: Helper class storing the `SecurityContext`. Uses `ThreadLocal` strategy by default to make security details accessible anywhere within the execution thread.

```java
// Accessing authenticated user details anywhere in code:
Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
if (authentication != null && authentication.isAuthenticated()) {
    String currentUsername = authentication.getName();
}
```

---

### Q26. How does `PasswordEncoder` work and why is `BCryptPasswordEncoder` recommended?
**Answer:**
`PasswordEncoder` interface defines password hashing and verification:
```java
String encode(CharSequence rawPassword);
boolean matches(CharSequence rawPassword, String encodedPassword);
```

**Why `BCryptPasswordEncoder`?**
*   **Adaptive Hashing**: Uses Key Derivation Function (Bcrypt) with configurable work factor / strength (log rounds).
*   **Random Salting**: Automatically generates a random salt for every password and embeds the salt in the output hash string `$2a$10$e8N...`. Prevents rainbow table attacks.

---

## 🔹 Module 6: CSRF (Cross-Site Request Forgery) Questions (28:58)

### Q27. What is a CSRF attack and how does it happen?
**Answer:**
Cross-Site Request Forgery (CSRF) tricks an authenticated victim's web browser into sending an unwanted HTTP request (e.g., money transfer, password change) to a vulnerable site where the user is currently authenticated via cookies.

```
 [ User Browser ] (Authenticated on Bank.com with Cookie)
        │
        ├────────────────► Visits Malicious Website (Evil.com)
        │
 [ Evil.com ] ───────────► Sends POST Bank.com/transfer (Browser automatically attaches Bank Cookie!)
```

---

### Q28. How does Spring Security defend against CSRF attacks?
**Answer:**
Spring Security uses the **Synchronizer Token Pattern**:
1.  Server generates a random, cryptographically secure CSRF token associated with the session.
2.  Server embeds token in hidden form input or sends via custom response header (`X-CSRF-TOKEN`).
3.  State-changing requests (`POST`, `PUT`, `DELETE`, `PATCH`) must include the matching CSRF token.
4.  Requests missing or with mismatched tokens are rejected with `403 Forbidden`.

---

### Q29. When should CSRF protection be disabled or enabled?
**Answer:**
*   **Disable CSRF**: Stateless REST APIs using non-cookie authentication (e.g., JWT in `Authorization: Bearer` headers, OAuth 2.0 Bearer tokens).
*   **Enable CSRF**: Applications using cookie-based session management, browser-rendered HTML forms (Thymeleaf, JSP), or single-page apps (React/Angular) storing session in cookies.

---

### Q30. How is CSRF configured in Spring Security 6 / Spring Boot 3 for Single Page Applications (React/Angular)?
**Answer:**
In Spring Security 6, CSRF protection is deferred by default. Use `CookieCsrfTokenRepository.withHttpOnlyFalse()` to expose the cookie to frontend JavaScript:

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .csrf(csrf -> csrf
            .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
            .csrfTokenRequestHandler(new SpaCsrfTokenRequestHandler())
        )
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated());
    
    return http.build();
}
```

---
### Q30. How Spring Security works Internally?
**Answer:**

<img width="1154" height="565" alt="image" src="https://github.com/user-attachments/assets/dc5221a4-4d21-4cbc-b000-14f95b2bb096" />

## Detailed Step-by-Step Breakdown

### Step 1: Security Filter Chain
`SecurityFilterChain` is used by `FilterChainProxy` to determine which Spring Security filter instances should be invoked for the current request. 

Spring Security maintains a filter chain where each filter performs a specific role. Each filter attempts to process the request and extract/verify authentication information. For example, `UsernamePasswordAuthenticationFilter` authenticates users by validating a username and password. These filters run in a strict, predefined order due to inter-filter dependencies. When a client sends a request to the server, the application container creates a filter chain to process the incoming `HttpServletRequest` based on the request URI path.

### Step 2: AuthenticationManager
Once the request passes through the appropriate filter in the chain, it is sent to the `AuthenticationManager`. `AuthenticationManager` is a core interface that provides authentication services to the application. Its primary purpose is to attempt authentication on the passed `Authentication` object and return a fully populated `Authentication` object if successful. 

The `AuthenticationManager` interface defines the contract for authentication but does not perform actual credential checks itself. `ProviderManager` is the default concrete implementation of `AuthenticationManager`.

### Step 3: ProviderManager
`ProviderManager` handles the authentication orchestration. It operates as a manager that maintains and iterates through a list of configured `AuthenticationProvider` instances to verify whether a user's credentials are valid.

### Step 4: Authentication Providers
`AuthenticationProvider` implementations work under `ProviderManager`. Each `AuthenticationProvider` performs a specific type of authentication logic:
- `DaoAuthenticationProvider`: Supports username/password-based authentication.
- `JwtAuthenticationProvider`: Supports authenticating JWT (JSON Web Tokens).

### Step 5: DaoAuthenticationProvider
`DaoAuthenticationProvider` is an `AuthenticationProvider` implementation that leverages a `UserDetailsService` and a `PasswordEncoder` to validate username and password credentials.

### Step 6: UserDetailsService
With the help of `UserDetailsService`, `DaoAuthenticationProvider` retrieves user credentials (username, hashed password, authorities) from the database or user store. If the user is not found, a `UsernameNotFoundException` is thrown; otherwise, a `UserDetails` object is returned to the provider.

### Step 7: UserService / UserDetails Verification
`DaoAuthenticationProvider` verifies the submitted login credentials against the `UserDetails` object retrieved from the database (using `PasswordEncoder`). If the credentials match and the account is active/valid, it returns a fully authenticated `Authentication` object back to the `ProviderManager`.

### Step 8: Security Filter Receives Authentication
The `ProviderManager` passes the fully authenticated `Authentication` object back to the invoking security filter. The filter then populates the `SecurityContextHolder`.

### Step 9: SecurityContextHolder
`SecurityContextHolder` is the central storage where Spring Security holds the details of the currently authenticated principal. Spring Security is agnostic about how the `SecurityContextHolder` is populated—if it contains a valid `Authentication` object, the user is recognized as authenticated for the current thread/session context.

> [!NOTE]
> Once the `SecurityContextHolder` is populated, subsequent requests within the user's session can access secured API endpoints without requiring credentials to be re-sent on every request.

*Created from YouTube tutorial: ["Master Spring Security Interviews — 30 Questions in One Shot !"](https://www.youtube.com/watch?v=PHge4bdQ7bU)*
