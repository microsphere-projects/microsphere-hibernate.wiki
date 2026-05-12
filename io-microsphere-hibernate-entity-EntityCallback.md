# EntityCallback

**Type:** `Interface` | **Module:** `microsphere-hibernate-core` | **Package:** `io.microsphere.hibernate.entity` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/entity/EntityCallback.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/entity/EntityCallback.java)

## Overview

The lifecycle callback interface for entity.

### Declaration

```java
public interface EntityCallback
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.0-SNAPSHOT`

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
    <artifactId>microsphere-hibernate-core</artifactId>
    <version>${microsphere-hibernate.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-hibernate-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-hibernate#getting-started) guide.

### Import

```java
import io.microsphere.hibernate.entity.EntityCallback;
```

## See Also

- `org.hibernate.Interceptor`
- `org.hibernate.event.spi.LoadEventListener`
- `org.hibernate.event.spi.LockEventListener`
- `org.hibernate.event.spi.MergeEventListener`
- `org.hibernate.event.spi.PersistEventListener`
- `org.hibernate.event.spi.RefreshEventListener`
- `org.hibernate.event.spi.ReplicateEventListener`
- `org.hibernate.event.spi.PreLoadEventListener`
- `org.hibernate.event.spi.PostLoadEventListener`
- `org.hibernate.event.spi.PreFlushEventListener`
- `org.hibernate.event.spi.PreInsertEventListener`
- `org.hibernate.event.spi.PostInsertEventListener`
- `org.hibernate.event.spi.PreUpdateEventListener`
- `org.hibernate.event.spi.PostUpdateEventListener`
- `org.hibernate.event.spi.PreDeleteEventListener`
- `org.hibernate.event.spi.PostDeleteEventListener`
- `org.hibernate.event.spi.PreUpsertEventListener`
- `org.hibernate.event.spi.PostUpsertEventListener`
- `org.hibernate.event.spi.PreCollectionRecreateEventListener`
- `org.hibernate.event.spi.PostCollectionRecreateEventListener`
- `org.hibernate.event.spi.PreCollectionRemoveEventListener`
- `org.hibernate.event.spi.PostCollectionRemoveEventListener`
- `org.hibernate.event.spi.PreCollectionUpdateEventListener`
- `org.hibernate.event.spi.PostCollectionUpdateEventListener`
- `org.hibernate.event.spi.EventType`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
