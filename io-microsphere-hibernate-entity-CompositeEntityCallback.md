# CompositeEntityCallback

**Type:** `Class` | **Module:** `microsphere-hibernate-core` | **Package:** `io.microsphere.hibernate.entity` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/entity/CompositeEntityCallback.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/entity/CompositeEntityCallback.java)

## Overview

Composite `EntityCallback`

### Example Usage
<pre>`EntityCallback loggingCallback = new LoggingEntityCallback();
  EntityCallback auditCallback = new AuditEntityCallback();
  List callbacks = Arrays.asList(loggingCallback, auditCallback);
  CompositeEntityCallback composite = new CompositeEntityCallback(callbacks);

  // The composite will invoke both callbacks in order
  composite.onPersist(myEntity, "MyEntity");
  composite.onLoad(entityId, "MyEntity", myEntity, LockMode.NONE,
                   false, null, null, LoadType.GET);
`</pre>

### Declaration

```java
public class CompositeEntityCallback implements EntityCallback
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
EntityCallback loggingCallback = new LoggingEntityCallback();
  EntityCallback auditCallback = new AuditEntityCallback();
  List<EntityCallback> callbacks = Arrays.asList(loggingCallback, auditCallback);
  CompositeEntityCallback composite = new CompositeEntityCallback(callbacks);

  // The composite will invoke both callbacks in order
  composite.onPersist(myEntity, "MyEntity");
  composite.onLoad(entityId, "MyEntity", myEntity, LockMode.NONE,
                   false, null, null, LoadType.GET);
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
import io.microsphere.hibernate.entity.CompositeEntityCallback;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onLoad` |  |
| `onPersist` |  |
| `onDelete` |  |
| `onMerge` |  |
| `onReplicate` |  |
| `onFlushDirty` |  |
| `onEvict` |  |
| `onLock` |  |
| `onRefresh` |  |
| `onPreLoad` |  |
| `onPostLoad` |  |
| `onPreDelete` |  |
| `onPostDelete` |  |
| `onPreRecreateCollection` |  |
| `onPostRecreateCollection` |  |
| `onPreCollectionRemove` |  |
| `onPostRemoveCollection` |  |
| `onPreUpdateCollection` |  |
| `onPostUpdateCollection` |  |
| `onPreInsert` |  |

## See Also

- `EntityCallback`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
