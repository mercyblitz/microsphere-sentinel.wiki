# Microsphere Alibaba Sentinel - API Documentation

Welcome to the **Microsphere Alibaba Sentinel** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.2.3-SNAPSHOT`
- **Java Compatibility:** Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-alibaba-sentinel](https://github.com/microsphere-projects/microsphere-alibaba-sentinel)

## Modules

### microsphere-alibaba-sentinel-commons

**`io.microsphere.alibaba.sentinel.common`**

- 📦 [AbstractSentinelPlugin](io-microsphere-alibaba-sentinel-common-AbstractSentinelPlugin) - Class - Since 1.0.0
- 📦 [SentinelContext](io-microsphere-alibaba-sentinel-common-SentinelContext) - Class - Since 1.0.0
- 🔌 [SentinelOperations](io-microsphere-alibaba-sentinel-common-SentinelOperations) - Interface - Since 1.0.0
- 🔌 [SentinelPlugin](io-microsphere-alibaba-sentinel-common-SentinelPlugin) - Interface - Since 1.0.0
- 🔌 [SentinelPluginRepository](io-microsphere-alibaba-sentinel-common-SentinelPluginRepository) - Interface - Since 1.0.0
- 📦 [SentinelTemplate](io-microsphere-alibaba-sentinel-common-SentinelTemplate) - Class - Since 1.0.0
- 📦 [SimpleSentinelPlugin](io-microsphere-alibaba-sentinel-common-SimpleSentinelPlugin) - Class - Since 1.0.0
- 📦 [SimpleSentinelPluginRepository](io-microsphere-alibaba-sentinel-common-SimpleSentinelPluginRepository) - Class - Since 1.0.0

**`io.microsphere.alibaba.sentinel.common.callback`**

- 🔌 [DefaultNodeEntryCallback](io-microsphere-alibaba-sentinel-common-callback-DefaultNodeEntryCallback) - Interface - Since 1.0.0

**`io.microsphere.alibaba.sentinel.common.constants`**

- 🔌 [SentinelConstants](io-microsphere-alibaba-sentinel-common-constants-SentinelConstants) - Interface - Since 1.0.0

**`io.microsphere.alibaba.sentinel.common.init`**

- 📦 [StatisticSlotCallbackSpiLoaderInitFunc](io-microsphere-alibaba-sentinel-common-init-StatisticSlotCallbackSpiLoaderInitFunc) - Class - Since 1.0.0

**`io.microsphere.alibaba.sentinel.common.reposistory`**

- 📦 [SentinelMetricsRepository](io-microsphere-alibaba-sentinel-common-reposistory-SentinelMetricsRepository) - Class - Since 1.0.0

**`io.microsphere.alibaba.sentinel.common.util`**

- 📦 [ProcessorSlotCallbackUtils](io-microsphere-alibaba-sentinel-common-util-ProcessorSlotCallbackUtils) - Class - Since 1.0.0
- 📦 [SentinelUtils](io-microsphere-alibaba-sentinel-common-util-SentinelUtils) - Class - Since 1.0.0

**`io.microsphere.alibaba.sentinel.event`**

- 📦 [ClusterNodeAddedEvent](io-microsphere-alibaba-sentinel-event-ClusterNodeAddedEvent) - Class - Since 1.0.0
- 🔌 [ClusterNodeAddedEventListener](io-microsphere-alibaba-sentinel-event-ClusterNodeAddedEventListener) - Interface - Since 1.0.0
- 📦 [SentinelNodeEventPublisher](io-microsphere-alibaba-sentinel-event-SentinelNodeEventPublisher) - Class - Since 1.0.0

**`io.microsphere.alibaba.sentinel.jmx`**

- 📦 [JMXSentinelPluginRepository](io-microsphere-alibaba-sentinel-jmx-JMXSentinelPluginRepository) - Class - Since 1.0.0

### microsphere-alibaba-sentinel-spring-boot

**`io.microsphere.alibaba.sentinel.spring.boot.autoconfigure`**

- 📦 [SentinelAlibabaDruidAutoConfiguration](io-microsphere-alibaba-sentinel-spring-boot-autoconfigure-SentinelAlibabaDruidAutoConfiguration) - Class - Since 1.0.0
- 📦 [SentinelMyBatisAutoConfiguration](io-microsphere-alibaba-sentinel-spring-boot-autoconfigure-SentinelMyBatisAutoConfiguration) - Class - Since 1.0.0
- 📦 [SentinelRedisAutoConfiguration](io-microsphere-alibaba-sentinel-spring-boot-autoconfigure-SentinelRedisAutoConfiguration) - Class - Since 1.0.0
- 📦 [SentinelSpringWebAutoConfiguration](io-microsphere-alibaba-sentinel-spring-boot-autoconfigure-SentinelSpringWebAutoConfiguration) - Class - Since 1.0.0

**`io.microsphere.alibaba.sentinel.spring.boot.condition`**

- 🏷️ [ConditionalOnSentinelAvailable](io-microsphere-alibaba-sentinel-spring-boot-condition-ConditionalOnSentinelAvailable) - Annotation - Since 1.0.0
- 🏷️ [ConditionalOnSentinelEnabled](io-microsphere-alibaba-sentinel-spring-boot-condition-ConditionalOnSentinelEnabled) - Annotation - Since 1.0.0

### microsphere-alibaba-sentinel-spring-cloud

**`io.microsphere.alibaba.sentinel.spring.cloud`**

- 📦 [SentinelCloudAutoConfiguration](io-microsphere-alibaba-sentinel-spring-cloud-SentinelCloudAutoConfiguration) - Class - Since 1.0.0

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-alibaba-sentinel#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-alibaba-sentinel#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-alibaba-sentinel#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-alibaba-sentinel](https://github.com/microsphere-projects/microsphere-alibaba-sentinel). To update, trigger the `wiki-publish` workflow.*
