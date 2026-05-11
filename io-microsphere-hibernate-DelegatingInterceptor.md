# DelegatingInterceptor

**Type:** `Class` | **Module:** `microsphere-hibernate-core` | **Package:** `io.microsphere.hibernate` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/DelegatingInterceptor.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-core/src/main/java/io/microsphere/hibernate/DelegatingInterceptor.java)

## Overview

Delegating `Interceptor`

### Declaration

```java
public class DelegatingInterceptor implements Interceptor, DelegatingWrapper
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
import io.microsphere.hibernate.DelegatingInterceptor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onLoad` |  |
| `onLoad` |  |
| `onPersist` |  |
| `onRemove` |  |
| `onFlushDirty` |  |
| `onFlushDirty` |  |
| `onSave` |  |
| `onSave` |  |
| `onDelete` |  |
| `onDelete` |  |
| `onCollectionRecreate` |  |
| `onCollectionRecreate` |  |
| `onCollectionRemove` |  |
| `onCollectionRemove` |  |
| `onCollectionUpdate` |  |
| `onCollectionUpdate` |  |
| `preFlush` |  |
| `postFlush` |  |
| `isTransient` |  |
| `findDirty` |  |

## See Also

- `Interceptor`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
