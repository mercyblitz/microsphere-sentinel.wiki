# JMXSentinelPluginRepository

**Type:** `Class` | **Module:** `microsphere-alibaba-sentinel-commons` | **Package:** `io.microsphere.alibaba.sentinel.jmx` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-sentinel-commons/src/main/java/io/microsphere/alibaba/sentinel/jmx/JMXSentinelPluginRepository.java`](https://github.com/microsphere-projects/microsphere-alibaba-sentinel/blob/main/microsphere-alibaba-sentinel-commons/src/main/java/io/microsphere/alibaba/sentinel/jmx/JMXSentinelPluginRepository.java)

## Overview

`SentinelPluginRepository` class based on JMX

### Declaration

```java
public class JMXSentinelPluginRepository implements SentinelPluginRepository, Prioritized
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

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-alibaba-sentinel-commons</artifactId>
    <version>${microsphere-alibaba-sentinel.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-alibaba-sentinel-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-alibaba-sentinel#getting-started) guide.

### Import

```java
import io.microsphere.alibaba.sentinel.jmx.JMXSentinelPluginRepository;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isInstalled` |  |
| `install` |  |
| `get` |  |
| `uninstall` |  |
| `clear` |  |
| `getAll` |  |
| `getPriority` |  |

## See Also

- `SentinelPluginRepository`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-sentinel](https://github.com/microsphere-projects/microsphere-alibaba-sentinel).*
