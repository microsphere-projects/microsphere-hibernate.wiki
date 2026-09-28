# Product

**Type:** `Class` | **Module:** `microsphere-hibernate-test` | **Package:** `io.microsphere.hibernate.test.entity` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/entity/Product.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/entity/Product.java)

## Overview

JPA entity representing a product, mapped to the `t_product` table.
Products participate in a many-to-many relationship with `Order`s via the
`t_order_product` join table.

### Example Usage
<pre>`Product product = new Product();
  product.setProductName("Laptop");

  Order order = new Order();
  order.setOrderNo("ORD001");
  order.getProducts().add(product);

  // Insert via StatelessSession
  statelessSession.insert(product);
  Product loaded = statelessSession.get(Product.class, product.getId());
  assertEquals("Laptop", loaded.getProductName());
`</pre>

### Declaration

```java
public class Product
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
Product product = new Product();
  product.setProductName("Laptop");

  Order order = new Order();
  order.setOrderNo("ORD001");
  order.getProducts().add(product);

  // Insert via StatelessSession
  statelessSession.insert(product);
  Product loaded = statelessSession.get(Product.class, product.getId());
  assertEquals("Laptop", loaded.getProductName());
```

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
import io.microsphere.hibernate.test.entity.Product;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getId` | Returns the surrogate primary key of this product. |
| `setId` | Sets the surrogate primary key of this product. |
| `getProductName` | Returns the human-readable name of this product (e.g. `"Laptop"`). |
| `setProductName` | Sets the human-readable name of this product. |
| `getOrders` | Returns the set of `Order`s that include this product. |
| `setOrders` | Replaces the set of `Order`s that include this product. |

### Method Details

#### `getProductName`

```java
public String getProductName()
```

Returns the human-readable name of this product (e.g. `"Laptop"`).

#### `getOrders`

```java
public Set<Order> getOrders()
```

Returns the set of `Order`s that include this product.

#### `setOrders`

```java
public void setOrders(Set<Order> orders)
```

Replaces the set of `Order`s that include this product.

## See Also

- `Order`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
