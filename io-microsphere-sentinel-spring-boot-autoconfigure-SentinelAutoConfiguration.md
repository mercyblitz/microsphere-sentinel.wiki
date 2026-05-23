# SentinelAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-sentinel-spring-boot` | **Package:** `io.microsphere.sentinel.spring.boot.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-sentinel-spring-boot/src/main/java/io/microsphere/sentinel/spring/boot/autoconfigure/SentinelAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-sentinel/blob/main/microsphere-sentinel-spring-boot/src/main/java/io/microsphere/sentinel/spring/boot/autoconfigure/SentinelAutoConfiguration.java)

## Overview

Microsphere Sentinel Spring Boot Auto-Configuration

### Declaration

```java
public class SentinelAutoConfiguration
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
    <artifactId>microsphere-sentinel-spring-boot</artifactId>
    <version>${microsphere-sentinel.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-sentinel-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-sentinel#getting-started) guide.

### Import

```java
import io.microsphere.sentinel.spring.boot.autoconfigure.SentinelAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `sentinelRedisCommandInterceptor` |  |
| `sentinelHibernateInterceptorBeanPostProcessor` |  |
| `sentinelDruidFilterBeanPostProcessor` |  |
| `initSentinelMyBatisInterceptor` |  |

## See Also

- `com.alibaba.cloud.sentinel.custom.SentinelAutoConfiguration`

---

*This documentation was auto-generated from the source code of [microsphere-sentinel](https://github.com/microsphere-projects/microsphere-sentinel).*
