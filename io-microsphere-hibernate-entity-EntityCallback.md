# EntityCallback

**Type:** `Interface` | **Module:** `microsphere-hibernate-core` | **Package:** `io.microsphere.hibernate.entity` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/entity/EntityCallback.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/entity/EntityCallback.java)

## Overview

The lifecycle callback interface for entity.
The implementation class will be loaded by `ServiceLoader Java Services Loader`.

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

- `LoadEventListener`
- `PersistEventListener`
- `MergeEventListener`
- `DeleteEventListener`
- `ReplicateEventListener`
- `FlushEntityEventListener`
- `EvictEventListener`
- `LockEventListener`
- `RefreshEventListener`
- `PreLoadEventListener`
- `PostLoadEventListener`
- `PreDeleteEventListener`
- `PostDeleteEventListener`
- `PreUpdateEventListener`
- `PostUpdateEventListener`
- `PreInsertEventListener`
- `PostInsertEventListener`
- `PreUpsertEventListener`
- `PostUpsertEventListener`
- `PreCollectionRecreateEventListener`
- `PostCollectionRecreateEventListener`
- `PreCollectionRemoveEventListener`
- `PostCollectionRemoveEventListener`
- `PreCollectionUpdateEventListener`
- `PostCollectionUpdateEventListener`
- `EventType`
- `Interceptor`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
