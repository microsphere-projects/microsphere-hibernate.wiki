# HibernateTest

**Type:** `Annotation` | **Module:** `microsphere-hibernate-test` | **Package:** `io.microsphere.hibernate.test` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/HibernateTest.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/HibernateTest.java)

## Overview

Annotation that marks a JUnit Jupiter test class as a Hibernate test.



Registering this annotation on a test class will automatically:

  - Build a Hibernate `Configuration` from the given `#properties()` and
      entity packages from `#scanEntityPackages()`
  - Create a `SessionFactory` before all tests in the class
  - Open a `Session` and `StatelessSession` before each test method
  - Close the `Session` and `StatelessSession` after each test method
  - Close the `SessionFactory` after all tests in the class




Fields and method parameters annotated with `HibernateRuntime` will be injected
with the appropriate Hibernate component.

### Declaration

```java
public @interface HibernateTest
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
import io.microsphere.hibernate.test.HibernateTest;
```

## See Also

- `HibernateRuntime`
- `HibernateExtension`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
