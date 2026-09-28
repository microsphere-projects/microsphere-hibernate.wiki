# EntittyCallbackIntegrator

**Type:** `Class` | **Module:** `microsphere-hibernate-core` | **Package:** `io.microsphere.hibernate.entity` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/entity/EntittyCallbackIntegrator.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/entity/EntittyCallbackIntegrator.java)

## Overview

Hibernate `Integrator` for `EntityCallback`

### Example Usage
<pre>`// Register via META-INF/services/org.hibernate.integrator.spi.Integrator
  // (file content: io.microsphere.hibernate.entity.EntittyCallbackIntegrator)

  // Or register programmatically when building the SessionFactory:
  Configuration configuration = new Configuration()
      .addAnnotatedClass(User.class);
  SessionFactory sessionFactory = configuration
      .buildSessionFactory(
          new StandardServiceRegistryBuilder()
              .applySettings(configuration.getProperties())
              .build()
      );

  // Once active, all EntityCallback implementations loaded via ServiceLoader
  // are notified for Hibernate events (load, persist, delete, merge, etc.)
`</pre>

### Declaration

```java
public class EntittyCallbackIntegrator implements Integrator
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
// Register via META-INF/services/org.hibernate.integrator.spi.Integrator
  // (file content: io.microsphere.hibernate.entity.EntittyCallbackIntegrator)

  // Or register programmatically when building the SessionFactory:
  Configuration configuration = new Configuration()
      .addAnnotatedClass(User.class);
  SessionFactory sessionFactory = configuration
      .buildSessionFactory(
          new StandardServiceRegistryBuilder()
              .applySettings(configuration.getProperties())
              .build()
      );

  // Once active, all EntityCallback implementations loaded via ServiceLoader
  // are notified for Hibernate events (load, persist, delete, merge, etc.)
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-hibernate-core</artifactId>
    <version>${microsphere-hibernate.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-hibernate-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-hibernate#getting-started) guide.

### Import

```java
import io.microsphere.hibernate.entity.EntittyCallbackIntegrator;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `integrate` | Registers the `EntityCallbackListener` for all supported Hibernate event types |
| `integrate` |  |
| `disintegrate` | Removes previously registered `EntityCallbackListener` listeners from the session factory. |

### Method Details

#### `integrate`

```java
public void integrate(Metadata metadata, SessionFactoryImplementor sessionFactory, SessionFactoryServiceRegistry serviceRegistry)
```

Registers the `EntityCallbackListener` for all supported Hibernate event types
on the given `SessionFactoryImplementor`.

#### `disintegrate`

```java
public void disintegrate(SessionFactoryImplementor sessionFactory, SessionFactoryServiceRegistry serviceRegistry)
```

Removes previously registered `EntityCallbackListener` listeners from the session factory.
This implementation is a no-op; all cleanup is handled by the session factory shutdown.

## See Also

- `Integrator`
- `DuplicationStrategy`
- `EntityCallbackListener`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
