# HibernateRuntime

**Type:** `Annotation` | **Module:** `microsphere-hibernate-test` | **Package:** `io.microsphere.hibernate.test` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/HibernateRuntime.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/HibernateRuntime.java)

## Overview

Annotation to inject Hibernate runtime components into test fields or method parameters.



Supported types for injection:

  - `org.hibernate.cfg.Configuration`
  - `org.hibernate.SessionFactory`
  - `org.hibernate.Session` (instance fields and parameters only, not static fields)
  - `org.hibernate.StatelessSession` (instance fields and parameters only, not static fields)

### Declaration

```java
public @interface HibernateRuntime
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
import io.microsphere.hibernate.test.HibernateRuntime;
```

## See Also

- `HibernateTest`
- `HibernateExtension`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
