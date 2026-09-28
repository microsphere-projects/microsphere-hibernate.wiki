# User

**Type:** `Class` | **Module:** `microsphere-hibernate-test` | **Package:** `io.microsphere.hibernate.test.entity` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/entity/User.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/entity/User.java)

## Overview

JPA entity representing a user, mapped to the `t_user` table.

### Example Usage
<pre>`User user = new User();
  user.setName("Tom");

  UserProfile profile = new UserProfile();
  profile.setIdCard("ID123456");
  profile.setUser(user);
  user.setProfile(profile);

  Order order = new Order();
  order.setOrderNo("ORD001");
  user.addOrder(order);

  // Persist via Hibernate Session
  session.persist(user);
`</pre>

### Declaration

```java
public class User
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.11-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
User user = new User();
  user.setName("Tom");

  UserProfile profile = new UserProfile();
  profile.setIdCard("ID123456");
  profile.setUser(user);
  user.setProfile(profile);

  Order order = new Order();
  order.setOrderNo("ORD001");
  user.addOrder(order);

  // Persist via Hibernate Session
  session.persist(user);
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-hibernate-test</artifactId>
    <version>${microsphere-hibernate.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-hibernate-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-hibernate#getting-started) guide.

### Import

```java
import io.microsphere.hibernate.test.entity.User;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `addOrder` | Adds the given `Order` to this user's order list and sets the back-reference |
| `getId` | Returns the surrogate primary key of this user. |
| `setId` | Sets the surrogate primary key of this user. |
| `getName` | Returns the display name of this user. |
| `setName` | Sets the display name of this user. |
| `getProfile` | Returns the `UserProfile` associated with this user, or `null` if none. |
| `setProfile` | Sets the `UserProfile` associated with this user. |
| `getOrders` | Returns the list of `Order`s belonging to this user. |
| `setOrders` | Replaces the entire list of `Order`s for this user. |

### Method Details

#### `addOrder`

```java
public void addOrder(Order order)
```

Adds the given `Order` to this user's order list and sets the back-reference
on the order so that both sides of the bidirectional relationship are kept in sync.

#### `getProfile`

```java
public UserProfile getProfile()
```

Returns the `UserProfile` associated with this user, or `null` if none.

#### `setProfile`

```java
public void setProfile(UserProfile profile)
```

Sets the `UserProfile` associated with this user.

#### `getOrders`

```java
public List<Order> getOrders()
```

Returns the list of `Order`s belonging to this user.

#### `setOrders`

```java
public void setOrders(List<Order> orders)
```

Replaces the entire list of `Order`s for this user.

## See Also

- `UserProfile`
- `Order`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
