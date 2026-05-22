# EntityCallbackListener

**Type:** `Class` | **Module:** `microsphere-hibernate-core` | **Package:** `io.microsphere.hibernate.entity` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/entity/EntityCallbackListener.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/entity/EntityCallbackListener.java)

## Overview

The listener class for `EntityCallback`

### Example Usage
<pre>`// Default constructor loads EntityCallback implementations via ServiceLoader
  EntityCallbackListener listener = new EntityCallbackListener();

  // Or supply callbacks directly (useful in tests)
  List callbacks = Arrays.asList(new LoggingEntityCallback());
  EntityCallbackListener listener = new EntityCallbackListener(callbacks);

  // The listener is registered by `EntittyCallbackIntegrator` on SessionFactory startup;
  // it translates Hibernate events into EntityCallback invocations automatically.
`</pre>

### Declaration

```java
class EntityCallbackListener implements LoadEventListener, PersistEventListener, MergeEventListener,
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.2-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Default constructor loads EntityCallback implementations via ServiceLoader
  EntityCallbackListener listener = new EntityCallbackListener();

  // Or supply callbacks directly (useful in tests)
  List<EntityCallback> callbacks = Arrays.asList(new LoggingEntityCallback());
  EntityCallbackListener listener = new EntityCallbackListener(callbacks);

  // The listener is registered by {@link EntittyCallbackIntegrator} on SessionFactory startup;
  // it translates Hibernate events into EntityCallback invocations automatically.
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
import io.microsphere.hibernate.entity.EntityCallbackListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onLoad` |  |
| `onDelete` |  |
| `onDelete` |  |
| `onPersist` |  |
| `onPersist` |  |
| `onMerge` |  |
| `onMerge` |  |
| `onReplicate` |  |
| `onFlushEntity` |  |
| `onEvict` |  |
| `onLock` |  |
| `onRefresh` |  |
| `onRefresh` |  |
| `onPreLoad` |  |
| `onPostLoad` |  |
| `onPreDelete` |  |
| `onPostDelete` |  |
| `onPreInsert` |  |
| `onPostInsert` |  |
| `onPreUpdate` |  |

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
- `EntityCallback`
- `EventType`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
