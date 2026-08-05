# StatisticSlotCallbackSpiLoaderInitFunc

**Type:** `Class` | **Module:** `microsphere-alibaba-sentinel-commons` | **Package:** `io.microsphere.alibaba.sentinel.common.init` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-sentinel-commons/src/main/java/io/microsphere/alibaba/sentinel/common/init/StatisticSlotCallbackSpiLoaderInitFunc.java`](https://github.com/microsphere-projects/microsphere-alibaba-sentinel/blob/main/microsphere-alibaba-sentinel-commons/src/main/java/io/microsphere/alibaba/sentinel/common/init/StatisticSlotCallbackSpiLoaderInitFunc.java)

## Overview

`InitFunc` for StatisticSlotCallback's `SpiLoader`

### Declaration

```java
public class StatisticSlotCallbackSpiLoaderInitFunc implements InitFunc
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
    <artifactId>microsphere-alibaba-sentinel-commons</artifactId>
    <version>${microsphere-alibaba-sentinel.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-alibaba-sentinel-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-alibaba-sentinel#getting-started) guide.

### Import

```java
import io.microsphere.alibaba.sentinel.common.init.StatisticSlotCallbackSpiLoaderInitFunc;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `init` |  |

## See Also

- `StatisticSlotCallbackRegistry`
- `DefaultNodeEntryCallback`
- `ProcessorSlotEntryCallback`
- `ProcessorSlotExitCallback`
- `SpiLoader`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-sentinel](https://github.com/microsphere-projects/microsphere-alibaba-sentinel).*
