# Order

**Type:** `Class` | **Module:** `microsphere-hibernate-test` | **Package:** `io.microsphere.hibernate.test.entity` | **Since:** `1.0.0`

> **Source:** [`microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/entity/Order.java`](https://github.com/microsphere-projects/microsphere-hibernate/blob/main/microsphere-hibernate-test/src/main/java/io/microsphere/hibernate/test/entity/Order.java)

## Overview

JPA entity representing a customer order, mapped to the `t_order` table.
An order belongs to a `User` and may contain multiple `Product`s via a
many-to-many join table (`t_order_product`).

### Example Usage
<pre>`Order order = new Order();
  order.setOrderNo("ORD001");

  Product product = new Product();
  product.setProductName("Laptop");
  order.getProducts().add(product);

  user.addOrder(order);
  session.persist(user); // cascades to order and products
`</pre>

### Declaration

```java
public class Order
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
Order order = new Order();
  order.setOrderNo("ORD001");

  Product product = new Product();
  product.setProductName("Laptop");
  order.getProducts().add(product);

  user.addOrder(order);
  session.persist(user); // cascades to order and products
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
import io.microsphere.hibernate.test.entity.Order;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getId` | Returns the surrogate primary key of this order. |
| `setId` | Sets the surrogate primary key of this order. |
| `getOrderNo` | Returns the business order number (e.g. `"ORD001"`). |
| `setOrderNo` | Sets the business order number. |
| `getUser` | Returns the `User` that placed this order. |
| `setUser` | Sets the `User` that placed this order. |
| `getProducts` | Returns the set of `Product`s associated with this order. |
| `setProducts` | Replaces the set of `Product`s for this order. |

### Method Details

#### `getOrderNo`

```java
public String getOrderNo()
```

Returns the business order number (e.g. `"ORD001"`).

#### `getProducts`

```java
public Set<Product> getProducts()
```

Returns the set of `Product`s associated with this order.

#### `setProducts`

```java
public void setProducts(Set<Product> products)
```

Replaces the set of `Product`s for this order.

## See Also

- `User`
- `Product`

---

*This documentation was auto-generated from the source code of [microsphere-hibernate](https://github.com/microsphere-projects/microsphere-hibernate).*
