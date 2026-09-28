# AbstractHibernateH2Test

**Type:** `Class` | **Module:** `microsphere-hibernate-test` | **Package:** `io.microsphere.hibernate.test` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/AbstractHibernateH2Test.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/AbstractHibernateH2Test.java)

## Overview

Abstract Hibernate Test for H2 Database

### Example Usage
<pre>{@code
  // Extend to write Hibernate integration tests backed by an in-memory H2 database
  class MyEntityTest extends AbstractHibernateH2Test {

### Declaration

```java
public abstract class AbstractHibernateH2Test extends AbstractHibernateTest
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
// Extend to write Hibernate integration tests backed by an in-memory H2 database
  class MyEntityTest extends AbstractHibernateH2Test {

      @Test
      void testPersistAndGet() {
          doInTransaction(() -> {
              session.persist(user);
              User found = session.get(User.class, user.getId());
              assertEquals(user, found);
          });
      }

      // Override createUser() to provide a custom User graph for tests
      @Override
      protected User createUser() {
          User user = new User();
          user.setName("Alice");
          return user;
      }
  }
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
import io.microsphere.hibernate.test.AbstractHibernateH2Test;
```

## See Also

- `AbstractHibernateTest`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
