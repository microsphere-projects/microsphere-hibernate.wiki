# HibernateExtension

**Type:** `Class` | **Module:** `microsphere-hibernate-test` | **Package:** `io.microsphere.hibernate.test` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/HibernateExtension.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/HibernateExtension.java)

## Overview

JUnit Jupiter extension that manages the Hibernate lifecycle for test classes annotated
with `HibernateTest`.



This extension:

  - Builds a `Configuration` and `SessionFactory` once per test class
      (shared by all nested test classes)
  - Opens a fresh `Session` and `StatelessSession` before each test method
  - Closes the `Session` and `StatelessSession` after each test method
  - Closes the `SessionFactory` after all tests complete
  - Injects Hibernate components into fields annotated with `HibernateRuntime`
  - Resolves method parameters annotated with `HibernateRuntime`




Static fields receive only `Configuration` and `SessionFactory`.
`Session` and `StatelessSession` are not injected into static fields
because they are per-test resources.

### Declaration

```java
public class HibernateExtension implements BeforeAllCallback, BeforeEachCallback,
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
import io.microsphere.hibernate.test.HibernateExtension;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `beforeAll` |  |
| `beforeEach` |  |
| `afterEach` |  |
| `afterAll` |  |
| `supportsParameter` |  |
| `resolveParameter` |  |

## See Also

- `HibernateTest`
- `HibernateRuntime`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
