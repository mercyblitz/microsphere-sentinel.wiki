# JMXSentinelPluginRepository

**Type:** `Class` | **Module:** `microsphere-sentinel-commons` | **Package:** `io.microsphere.sentinel.jmx` | **Since:** `1.0.0`

> **Source:** [`microsphere-sentinel-commons/src/main/java/io/microsphere/sentinel/jmx/JMXSentinelPluginRepository.java`](https://github.com/microsphere-projects/microsphere-sentinel/blob/main/microsphere-sentinel-commons/src/main/java/io/microsphere/sentinel/jmx/JMXSentinelPluginRepository.java)

## Overview

`SentinelPluginRepository` class based on JMX

### Declaration

```java
public class JMXSentinelPluginRepository implements SentinelPluginRepository, Prioritized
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
    <artifactId>microsphere-sentinel-commons</artifactId>
    <version>${microsphere-sentinel.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-sentinel-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-sentinel#getting-started) guide.

### Import

```java
import io.microsphere.sentinel.jmx.JMXSentinelPluginRepository;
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
| `newObjectName` |  |
| `doInMBeanServer` |  |

## See Also

- `SentinelPluginRepository`

---

*This documentation was auto-generated from the source code of [microsphere-sentinel](https://github.com/microsphere-projects/microsphere-sentinel).*
