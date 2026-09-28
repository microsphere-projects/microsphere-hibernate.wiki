# AbstractHibernateTest

**Type:** `Class` | **Module:** `microsphere-hibernate-test` | **Package:** `io.microsphere.hibernate.test` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/AbstractHibernateTest.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/AbstractHibernateTest.java)

## Overview

Abstract Hibernate Test

### Example Usage
<pre>{@code
  // Extend AbstractHibernateTest to write integration tests with a Hibernate SessionFactory
  class MyHibernateTest extends AbstractHibernateTest {

### Declaration

```java
abstract class AbstractHibernateTest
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
// Extend AbstractHibernateTest to write integration tests with a Hibernate SessionFactory
  class MyHibernateTest extends AbstractHibernateTest {

      @Override
      protected Configuration buildConfiguration() {
          return new Configuration()
              .addAnnotatedClass(User.class)
              .setProperty("hibernate.connection.url", "jdbc:h2:mem:testdb");
      }

      @Test
      void testPersist() {
          User user = new User();
          user.setName("Alice");
          Transaction tx = session.beginTransaction();
          session.persist(user);
          tx.commit();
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
import io.microsphere.hibernate.test.AbstractHibernateTest;
```

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
