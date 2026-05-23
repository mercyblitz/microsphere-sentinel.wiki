# ConditionalOnSentinelEnabled

**Type:** `Annotation` | **Module:** `microsphere-sentinel-spring-boot` | **Package:** `io.microsphere.sentinel.spring.boot.condition` | **Since:** `1.0.0`

> **Source:** [`microsphere-sentinel-spring-boot/src/main/java/io/microsphere/sentinel/spring/boot/condition/ConditionalOnSentinelEnabled.java`](https://github.com/microsphere-projects/microsphere-sentinel/blob/main/microsphere-sentinel-spring-boot/src/main/java/io/microsphere/sentinel/spring/boot/condition/ConditionalOnSentinelEnabled.java)

## Overview

Alibaba Sentinel Spring Boot Condition

### Declaration

```java
public @interface ConditionalOnSentinelEnabled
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
import io.microsphere.sentinel.spring.boot.condition.ConditionalOnSentinelEnabled;
```

## See Also

- `SentinelAutoConfiguration`

---

*This documentation was auto-generated from the source code of [microsphere-sentinel](https://github.com/microsphere-projects/microsphere-sentinel).*
