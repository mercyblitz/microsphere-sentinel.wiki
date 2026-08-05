# SentinelMetricsRepository

**Type:** `Class` | **Module:** `microsphere-alibaba-sentinel-commons` | **Package:** `io.microsphere.alibaba.sentinel.common.reposistory` | **Since:** `1.0.0`

> **Source:** [`microsphere-alibaba-sentinel-commons/src/main/java/io/microsphere/alibaba/sentinel/common/reposistory/SentinelMetricsRepository.java`](https://github.com/microsphere-projects/microsphere-alibaba-sentinel/blob/main/microsphere-alibaba-sentinel-commons/src/main/java/io/microsphere/alibaba/sentinel/common/reposistory/SentinelMetricsRepository.java)

## Overview

The Repository of Alibaba Sentinel Metrics

### Declaration

```java
public class SentinelMetricsRepository implements ProcessorSlotEntryCallback<DefaultNode>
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
import io.microsphere.alibaba.sentinel.common.reposistory.SentinelMetricsRepository;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onPass` |  |
| `onBlocked` |  |
| `findMetricNodes` | Find `MetricNode` Map by Context and Time Range |
| `findMetricNodes` | Find `MetricNode` List by Time Range |
| `findMetricNodes` | Find `MetricNode` List by Time Range and Resource |
| `getResource` | Get the resource name from the given `DefaultNode` |
| `getContext` | Get the context name associated with the given resource name |
| `getSentinelMetricsRepository` | Get the singleton instance of `SentinelMetricsRepository` |

### Method Details

#### `findMetricNodes`

```java
public List<MetricNode> findMetricNodes(long beginTimeMs, int recommendLines)
```

Find `MetricNode` Map by Context and Time Range

#### `findMetricNodes`

```java
public List<MetricNode> findMetricNodes(long beginTimeMs, long endTimeMs, String resource)
```

Find `MetricNode` List by Time Range and Resource

#### `getResource`

```java
public String getResource(DefaultNode node)
```

Get the resource name from the given `DefaultNode`

#### `getContext`

```java
public String getContext(String resource)
```

Get the context name associated with the given resource name

#### `getSentinelMetricsRepository`

```java
public static SentinelMetricsRepository getSentinelMetricsRepository()
```

Get the singleton instance of `SentinelMetricsRepository`

## See Also

- `ProcessorSlotEntryCallback`
- `DefaultNode`

---

*This documentation was auto-generated from the source code of [microsphere-alibaba-sentinel](https://github.com/microsphere-projects/microsphere-alibaba-sentinel).*
