# SentinelSpringWebAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-alibaba-sentinel-spring-boot` | **Package:** `io.microsphere.alibaba.sentinel.spring.boot.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-sentinel-spring-boot/src/main/java/io/microsphere/alibaba/sentinel/spring/boot/autoconfigure/SentinelSpringWebAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-alibaba-sentinel/blob/main/microsphere-alibaba-sentinel-spring-boot/src/main/java/io/microsphere/alibaba/sentinel/spring/boot/autoconfigure/SentinelSpringWebAutoConfiguration.java)

## Overview

The Spring Boot Auto-Configuration class of Alibaba Sentinel x Spring Web

### Declaration

```java
public class SentinelSpringWebAutoConfiguration
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.3-SNAPSHOT`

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
    <artifactId>microsphere-alibaba-sentinel-spring-boot</artifactId>
    <version>${microsphere-alibaba-sentinel.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-alibaba-sentinel-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-alibaba-sentinel#getting-started) guide.

### Import

```java
import io.microsphere.alibaba.sentinel.spring.boot.autoconfigure.SentinelSpringWebAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `sentinelHandlerMethodInterceptor` |  |

## See Also

- `com.alibaba.cloud.sentinel.custom.SentinelAutoConfiguration`
- `org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration`
- `org.springframework.boot.webmvc.autoconfigure.WebMvcAutoConfiguration`
- `io.microsphere.spring.boot.webmvc.autoconfigure.WebMvcAutoConfiguration`
- `org.springframework.boot.autoconfigure.web.reactive.WebFluxAutoConfiguration`
- `org.springframework.boot.webflux.autoconfigure.WebFluxAutoConfiguration`
- `io.microsphere.spring.boot.webflux.autoconfigure.WebFluxAutoConfiguration`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-sentinel](https://github.com/microsphere-projects/microsphere-alibaba-sentinel).*
