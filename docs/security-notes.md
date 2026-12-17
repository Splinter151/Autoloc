# AutoLoc — Spring Security Notes

## 1. Route Rule Ordering (`/api/admin/**` before `/api/**`)
Spring Security evaluates `requestMatchers` rules from **top to bottom** and applies the **first matching rule**. Because `/api/**` also matches `/api/admin/report`, placing `/api/**` first would grant access to regular `USER` accounts before `/api/admin/**` is ever checked. Declaring the more specific `/api/admin/**` rule first ensures only `ADMIN` users can reach admin routes.

## 2. `401 Unauthorized` vs. `403 Forbidden`
* **401 Unauthorized (Authentication failure):** The request lacks valid credentials (anonymous request or wrong username/password), so Spring Security does not know who the user is.
* **403 Forbidden (Authorization failure):** The user is successfully authenticated (e.g., `student` with role `USER`), but their role lacks permission to access the requested resource (e.g., `/api/admin/report`).

## 3. Why Passwords Are Encoded with BCrypt
Storing plain-text passwords exposes every account immediately if the database or source code is leaked. **BCrypt** is a one-way adaptive hashing algorithm that automatically generates a unique random salt per password and uses a configurable work factor, making rainbow-table and brute-force attacks computationally expensive.

## 4. In-Memory Users vs. Production Limitations
`InMemoryUserDetailsManager` is ideal for classroom demos because it requires zero database setup. However, it is unsuitable for production because users reset whenever the server restarts, cannot be dynamically registered or updated at runtime, and do not scale across multiple application instances.

## 5. Loading Users and Roles from MySQL
To persist users in MySQL, we would:
1. Create a `UserAccount` (or `Employe` / `Client`) JPA `@Entity` storing `username`, BCrypt-hashed `password`, `enabled` flag, and roles.
2. Create a Spring Data `UserRepository` (`findByUsername(String username)`).
3. Implement a custom **`UserDetailsService`** bean that queries `UserRepository` and maps the database entity into Spring Security's `UserDetails` object.
