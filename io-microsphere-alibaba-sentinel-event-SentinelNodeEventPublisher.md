# SentinelNodeEventPublisher

**Type:** `Class` | **Module:** `microsphere-alibaba-sentinel-commons` | **Package:** `io.microsphere.alibaba.sentinel.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-sentinel-commons/src/main/java/io/microsphere/alibaba/sentinel/event/SentinelNodeEventPublisher.java`](https://github.com/microsphere-projects/microsphere-alibaba-sentinel/blob/main/microsphere-alibaba-sentinel-commons/src/main/java/io/microsphere/alibaba/sentinel/event/SentinelNodeEventPublisher.java)

## Overview

The Event Publisher of Alibaba Sentinel's `Node`

### Declaration

```java
public class SentinelNodeEventPublisher implements ProcessorSlotEntryCallback<DefaultNode>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.2-SNAPSHOT`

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
import io.microsphere.alibaba.sentinel.event.SentinelNodeEventPublisher;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getSentinelNodeEventPublisher` | Processed the mapping between Sentinel resource name and `ClusterNode` |

### Method Details

#### `getSentinelNodeEventPublisher`

```java
public static SentinelNodeEventPublisher getSentinelNodeEventPublisher()
```

Processed the mapping between Sentinel resource name and `ClusterNode`
/
private final ConcurrentMap processedResourceClusterNodes = newConcurrentHashMap(256);

public SentinelNodeEventPublisher() {
this(null);
}

public SentinelNodeEventPublisher(@Nullable Executor eventDispatcherExecutor) {
this.eventDispatcher = of(eventDispatcherExecutor);
}

public SentinelNodeEventPublisher addEventListener(ClusterNodeAddedEventListener eventListener) {
this.eventDispatcher.addEventListener(eventListener);
return this;
}

public SentinelNodeEventPublisher removeEventListener(ClusterNodeAddedEventListener eventListener) {
this.eventDispatcher.removeEventListener(eventListener);
return this;
}

## See Also

- `ProcessorSlotEntryCallback`
- `DefaultNode`
- `ClusterNodeAddedEvent`
- `ClusterNodeAddedEventListener`
- `NodeSelectorSlot`
- `ClusterBuilderSlot`
- `StatisticSlot`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-sentinel](https://github.com/microsphere-projects/microsphere-alibaba-sentinel).*
