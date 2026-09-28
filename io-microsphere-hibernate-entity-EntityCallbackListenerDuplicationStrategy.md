# EntityCallbackListenerDuplicationStrategy

**Type:** `Class` | **Module:** `microsphere-hibernate-core` | **Package:** `io.microsphere.hibernate.entity` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/entity/EntityCallbackListenerDuplicationStrategy.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/entity/EntityCallbackListenerDuplicationStrategy.java)

## Overview

`DuplicationStrategy` class for `EntityCallbackListener`

### Example Usage
<pre>`// Used internally by EntittyCallbackIntegrator to prevent duplicate listener registration
  EntityCallbackListenerDuplicationStrategy strategy = new EntityCallbackListenerDuplicationStrategy();

  EntityCallbackListener listener1 = new EntityCallbackListener();
  EntityCallbackListener listener2 = new EntityCallbackListener();
  boolean match = strategy.areMatch(listener1, listener2); // true — same class

  DuplicationStrategy.Action action = strategy.getAction(); // KEEP_ORIGINAL
`</pre>

### Declaration

```java
class EntityCallbackListenerDuplicationStrategy implements DuplicationStrategy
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
// Used internally by EntittyCallbackIntegrator to prevent duplicate listener registration
  EntityCallbackListenerDuplicationStrategy strategy = new EntityCallbackListenerDuplicationStrategy();

  EntityCallbackListener listener1 = new EntityCallbackListener();
  EntityCallbackListener listener2 = new EntityCallbackListener();
  boolean match = strategy.areMatch(listener1, listener2); // true — same class

  DuplicationStrategy.Action action = strategy.getAction(); // KEEP_ORIGINAL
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
import io.microsphere.hibernate.entity.EntityCallbackListenerDuplicationStrategy;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `areMatch` | Returns `true` if both `listener` and `original` are instances of |
| `getAction` | Returns `org.hibernate.event.service.spi.DuplicationStrategy.Action#KEEP_ORIGINAL`, |

### Method Details

#### `areMatch`

```java
public boolean areMatch(Object listener, Object original)
```

Returns `true` if both `listener` and `original` are instances of
`EntityCallbackListener`, preventing duplicate registrations.

#### `getAction`

```java
public Action getAction()
```

Returns `org.hibernate.event.service.spi.DuplicationStrategy.Action#KEEP_ORIGINAL`,
meaning the first registered `EntityCallbackListener` is retained when a duplicate is detected.

## See Also

- `EntityCallbackListener`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
