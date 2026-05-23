# AbstractSentinelPlugin

**Type:** `Class` | **Module:** `microsphere-sentinel-commons` | **Package:** `io.microsphere.sentinel.common` | **Since:** `1.0.0`

> **Source:** [`microsphere-sentinel-commons/src/main/java/io/microsphere/sentinel/common/AbstractSentinelPlugin.java`](https://github.com/microsphere-projects/microsphere-sentinel/blob/main/microsphere-sentinel-commons/src/main/java/io/microsphere/sentinel/common/AbstractSentinelPlugin.java)

## Overview

Abstract `SentinelPlugin` class

### Declaration

```java
public abstract class AbstractSentinelPlugin implements SentinelPlugin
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
import io.microsphere.sentinel.common.AbstractSentinelPlugin;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `enable` | Enable this `SentinelPlugin` |
| `disable` | Disable this `SentinelPlugin` |
| `isEnabled` |  |
| `setEnabled` |  |
| `getName` |  |
| `getContextName` |  |
| `getOrigin` |  |
| `getResourceType` |  |
| `getTrafficType` |  |

## See Also

- `SentinelPlugin`

---

*This documentation was auto-generated from the source code of [microsphere-sentinel](https://github.com/microsphere-projects/microsphere-sentinel).*
