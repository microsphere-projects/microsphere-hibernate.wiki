# DelegatingInterceptor

**Type:** `Class` | **Module:** `microsphere-hibernate-core` | **Package:** `io.microsphere.hibernate` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/DelegatingInterceptor.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/DelegatingInterceptor.java)

## Overview

Delegating `Interceptor`

### Example Usage
<pre>{@code
  // Wrap a custom Interceptor to extend it
  Interceptor myInterceptor = new EmptyInterceptor() {

### Declaration

```java
public class DelegatingInterceptor implements Interceptor, DelegatingWrapper
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.1-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Wrap a custom Interceptor to extend it
  Interceptor myInterceptor = new EmptyInterceptor() {
      @Override
      public boolean onLoad(Object entity, Object id, Object[] state,
                            String[] propertyNames, Type[] types) {
          System.out.println("Loading entity: " + entity);
          return false;
      }
  };
  DelegatingInterceptor interceptor = new DelegatingInterceptor(myInterceptor);

  // Pass null to fall back to EmptyInterceptor.INSTANCE
  DelegatingInterceptor defaultInterceptor = new DelegatingInterceptor(null);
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
import io.microsphere.hibernate.DelegatingInterceptor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onLoad` | Creates a new `DelegatingInterceptor` wrapping the given delegate. |
| `onPersist` |  |
| `onRemove` |  |
| `onFlushDirty` |  |
| `onFlushDirty` | Called when a dirty entity is detected during flush; delegates to the wrapped `Interceptor`. |
| `onSave` | Called when an entity is saved; delegates to the wrapped `Interceptor`. |
| `onSave` | Called when an entity is saved; delegates to the wrapped `Interceptor`. |
| `onDelete` | Called when an entity is deleted; delegates to the wrapped `Interceptor`. |
| `onDelete` |  |
| `onCollectionRecreate` | Called when a collection is recreated; delegates to the wrapped `Interceptor`. |
| `onCollectionRecreate` |  |
| `onCollectionRemove` | Called when a collection is removed; delegates to the wrapped `Interceptor`. |
| `onCollectionRemove` |  |
| `onCollectionUpdate` | Called when a collection is updated; delegates to the wrapped `Interceptor`. |
| `onCollectionUpdate` |  |
| `preFlush` |  |
| `postFlush` |  |
| `isTransient` |  |
| `findDirty` | Finds dirty properties of the given entity; delegates to the wrapped `Interceptor`. |
| `findDirty` |  |

### Method Details

#### `onLoad`

```java
public boolean onLoad(Object entity, Serializable id, Object[] state, String[] propertyNames, Type[] types)
```

Creates a new `DelegatingInterceptor` wrapping the given delegate.
If `delegate` is `null`, `org.hibernate.internal.EmptyInterceptor#INSTANCE` is used.

#### `onFlushDirty`

```java
public boolean onFlushDirty(Object entity, Serializable id, Object[] currentState, Object[] previousState, String[] propertyNames, Type[] types)
```

Called when a dirty entity is detected during flush; delegates to the wrapped `Interceptor`.

#### `onSave`

```java
public boolean onSave(Object entity, Serializable id, Object[] state, String[] propertyNames, Type[] types)
```

Called when an entity is saved; delegates to the wrapped `Interceptor`.

#### `onSave`

```java
public boolean onSave(Object entity, Object id, Object[] state, String[] propertyNames, Type[] types)
```

Called when an entity is saved; delegates to the wrapped `Interceptor`.

#### `onDelete`

```java
public void onDelete(Object entity, Serializable id, Object[] state, String[] propertyNames, Type[] types)
```

Called when an entity is deleted; delegates to the wrapped `Interceptor`.

#### `onCollectionRecreate`

```java
public void onCollectionRecreate(Object collection, Serializable key)
```

Called when a collection is recreated; delegates to the wrapped `Interceptor`.

#### `onCollectionRemove`

```java
public void onCollectionRemove(Object collection, Serializable key)
```

Called when a collection is removed; delegates to the wrapped `Interceptor`.

#### `onCollectionUpdate`

```java
public void onCollectionUpdate(Object collection, Serializable key)
```

Called when a collection is updated; delegates to the wrapped `Interceptor`.

#### `findDirty`

```java
public int[] findDirty(Object entity, Serializable id, Object[] currentState, Object[] previousState, String[] propertyNames, Type[] types)
```

Finds dirty properties of the given entity; delegates to the wrapped `Interceptor`.

## See Also

- `Interceptor`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
