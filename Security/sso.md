# How to Enable SSO (Single Sign-On) for an Internal Enterprise Application

## 1. What is SSO?

Single Sign-On (SSO) allows employees to access multiple internal enterprise applications using a single corporate login.

Instead of maintaining separate usernames and passwords for every application, authentication is centralized through an Identity Provider (IdP), such as:

- Okta
- Microsoft Entra ID (Azure AD)
- Ping Identity

For a Spring Boot application, I would typically use **OpenID Connect (OIDC) with OAuth 2.0 Authorization Code Flow**.

## 2. High-Level Architecture

```text
           Employee / Internal User
                     |
                     |
             Opens Internal App
                     |
                     v
          +----------------------+
          |  Internal Application|
          |   React / Spring Boot|
          +----------------------+
                     |
                     | Not authenticated
                     |
                     v
          +----------------------+
          |     Okta (IdP)       |
          |                      |
          | Corporate Login      |
          | MFA                  |
          | Identity Verification|
          +----------------------+
                     |
                     | Authorization Code
                     | Token Exchange
                     v
          +----------------------+
          |   Spring Boot        |
          |   Backend            |
          |                      |
          | JWT Validation       |
          | User Identity        |
          | Role Mapping         |
          +----------------------+
                     |
                     v
          +----------------------+
          | Authorization (RBAC)|
          |                      |
          | Admin                |
          | Manager              |
          | Viewer               |
          +----------------------+
                     |
                     v
              Application Access
```

## 3. Steps to Enable SSO

| Step | Activity | Responsibility |
|---|---|---|
| 1 | Register the internal application in Okta | IAM Team |
| 2 | Select authentication protocol (OIDC/SAML) | Architect / IAM |
| 3 | Configure redirect URI and logout URI | Development Team |
| 4 | Obtain Client ID and Client Secret | IAM Team |
| 5 | Configure Spring Security | Development Team |
| 6 | Configure user groups and application roles | IAM / Application Team |
| 7 | Test authentication, authorization and logout | QA / Security |

### Step 1: Register Application with Okta

The application team works with the IAM team to register the application in Okta.

For example:

- Application Name: Employee Portal
- Application URL: https://internal.company.com
- Redirect URI: https://internal.company.com/login/oauth2/code/okta
- Logout URI: https://internal.company.com/logout
- Protocol: OpenID Connect
- Grant Type: Authorization Code

Okta provides:

- Client ID
- Client Secret
- Issuer URL
- Authorization Endpoint
- Token Endpoint
- JWKS Endpoint

### Step 2: Configure Spring Boot Application

Add Spring Security OAuth2 Client dependency.

Example Maven dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

Configure application.yml:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          okta:
            client-id: ${OKTA_CLIENT_ID}
            client-secret: ${OKTA_CLIENT_SECRET}
            scope:
              - openid
              - profile
              - email

        provider:
          okta:
            issuer-uri: https://company.okta.com/oauth2/default
```

### Step 3: Configure Spring Security

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2Login(Customizer.withDefaults());

        return http.build();
    }
}
```

This enables the application to redirect unauthenticated users to Okta.

### Step 4: User Authentication Flow

1. Employee opens the internal application.
2. Application checks whether the user is authenticated.
3. If the user is not authenticated, Spring Security redirects the browser to Okta.
4. Okta authenticates the employee using corporate credentials.
5. Okta applies MFA policies if required.
6. After successful authentication, Okta redirects the browser to the application's callback URL with an authorization code.
7. Backend exchanges the authorization code for tokens.
8. Application validates the ID token and establishes an authenticated session.
9. Application extracts user information and group claims.
10. Application checks roles and permissions before allowing access.

## 4. Authentication vs Authorization

These are two different concepts.

| Authentication | Authorization |
|---|---|
| Who are you? | What are you allowed to do? |
| Handled through Okta | Handled by application security |
| Verifies employee identity | Verifies employee permissions |
| Login and MFA | RBAC and access policies |

Example:

An employee successfully logs in through Okta.

However, the employee may have only Viewer permissions.

The application should prevent that employee from accessing Admin functionality.

## 5. Enterprise Security Considerations

For production applications, consider the following:

1. **MFA:** Enforce multi-factor authentication through the corporate IdP.
2. **RBAC:** Map employee groups to application roles.
3. **JWT Validation:** Validate signature, issuer, audience and expiration.
4. **Session Management:** Implement secure session timeout and logout.
5. **Secrets Management:** Store client secrets in Azure Key Vault or AWS Secrets Manager.
6. **Audit Logging:** Capture successful and unsuccessful login attempts.
7. **User Provisioning:** Define how employees are granted and revoked application access.
8. **Network Security:** Apply corporate network and access restrictions.
9. **CSRF Protection:** Protect browser-based application sessions.
10. **Token Security:** Avoid exposing sensitive tokens to browser scripts or logs.

## 6. SSO Across Multiple Internal Applications

One of the biggest advantages of SSO is that employees can access multiple applications without repeatedly entering their credentials.

Example:

```text
                  Employee
                     |
                     v
               Corporate Login
                     |
                     v
                Okta (IdP)
                     |
          +----------+----------+
          |          |          |
          v          v          v
       App A       App B      App C
       Portal      Reports    Trading
          |          |          |
          v          v          v
       Spring     Spring     Spring
       Boot       Boot       Boot
```

Example execution:

1. Employee logs into Application A.
2. Application A redirects the employee to Okta.
3. Employee authenticates successfully.
4. Okta establishes its own authenticated session.
5. Employee opens Application B.
6. Application B redirects the employee to Okta.
7. Okta recognizes the existing authenticated session.
8. Okta completes authentication for Application B without asking the employee to enter credentials again, subject to applicable policies.

**Important:** Each application still needs its own client registration, token validation and authorization rules. SSO does not automatically grant access to every application.

## 7. How to Explain SSO in a Senior Lead Interview

"To enable SSO for an internal enterprise application, I would integrate the application with the corporate Identity Provider, such as Okta, using OpenID Connect.

First, I would coordinate with the IAM team to register the application and configure the Client ID, Client Secret, redirect URI and logout URI.

On the application side, I would configure Spring Security to use OAuth 2.0 Authorization Code Flow.

When an employee accesses the application, they are redirected to Okta for authentication. After successful authentication, Okta returns an authorization code, which the backend exchanges for tokens.

The application validates the tokens, extracts the employee identity and group claims, and enforces application-level authorization using RBAC.

I would also ensure MFA, secure session management, token validation, audit logging and centralized secrets management."

## 8. Important Interview Questions

1. What is the difference between SSO, OAuth 2.0 and OpenID Connect?
2. What is the difference between SAML and OIDC?
3. What happens when a user accesses an application without an authenticated session?
4. What is the difference between an ID token and an access token?
5. How does Spring Security integrate with Okta?
6. How do you validate JWT tokens?
7. How do you implement RBAC?
8. How does SSO work across multiple internal applications?
9. What happens when an employee leaves the organization?
10. How do you handle token expiration and session timeout?

## 9. Key Takeaway

- **Okta / Entra ID:** Centralized authentication.
- **OIDC:** Identity authentication protocol.
- **OAuth 2.0:** Authorization framework.
- **Spring Security:** Application authentication integration.
- **JWT:** Carries signed claims.
- **RBAC:** Controls application-level permissions.
- **MFA:** Adds another layer of authentication security.
- **Key Vault:** Securely stores application secrets.

SSO centralizes authentication, while each application remains responsible for enforcing its own authorization and security policies.
