# [Background](Background.md)

### [Motivation and History](Background.md#motivation-and-history)

* [Why Did Google Need Flogger?](Background.md#why-did-google-need-flogger)
* [Benefits of a Unified Logging API](Background.md#benefits-of-a-unified-logging-api)

### [API Design Choices](Background.md#api-design-choices)

* [Fluent API Choices](Background.md#fluent-api-choices)
* [Instantiating Loggers](Background.md#instantiating-loggers)
* [Platform and Initialization](Background.md#platform-and-initialization)

# [Installing Flogger](Installing-Flogger.md)

### [Maven Dependencies](Installing-Flogger.md#maven-dependencies)

### [Choosing Your Backend](Installing-Flogger.md#choosing-your-backend)

# [Basic Usage](Basic-Usage.md)

### [Hello World](Basic-Usage.md#hello-world)

### [Rate Limiting](Basic-Usage.md#rate-limiting)

### [Tags and Metadata](Basic-Usage.md#tags-and-metadata)

* [Custom Metadata Keys](Basic-Usage.md#custom-metadata-keys)

# [Advanced Usage](Advanced-Usage.md)

### [Contexts and Scopes](Advanced-Usage.md#contexts-and-scopes)

* [Scoped Tags and Metadata](Advanced-Usage.md#scoped-tags-and-metadata)
* [Log Level Control](Advanced-Usage.md#log-level-control)
* [Grpc Context Propagation](Advanced-Usage.md#grpc-context-propagation)

### [Log Aggregation](Advanced-Usage.md#log-aggregation)

* [Common Use Cases](Advanced-Usage.md#common-use-cases)
* [Scope Providers and Per Request Logging](Advanced-Usage.md#scope-providers-and-per-request-logging)
* [Caveats and Limitations](Advanced-Usage.md#caveats-and-limitations)

### [Custom Formatting](Advanced-Usage.md#custom-formatting)

### [Procedural Metadata](Advanced-Usage.md#procedural-metadata)

# [Writing New Backends](Writing-New-Backends.md)

### [Backend API and Principles](Writing-New-Backends.md#backend-api-and-principles)

### [Message Formatting](Writing-New-Backends.md#message-formatting)

### [Handling Metadata](Writing-New-Backends.md#handling-metadata)

* [Custom Behaviour](Writing-New-Backends.md#custom-behaviour)

# [Writing New Fluent Loggers](Writing-New-Fluent-Loggers.md)

### [Pros and Cons](Writing-New-Fluent-Loggers.md#pros-and-cons)

### [Custom Format Syntax](Writing-New-Fluent-Loggers.md#custom-format-syntax)

### [Extending the API](Writing-New-Fluent-Loggers.md#extending-the-api)

# [Advanced How To](Advanced-How-To.md)

### [Per Request Logging Configuration](Advanced-How-To.md#per-request-logging-configuration)

### [Structured Logging](Advanced-How-To.md#structured-logging)
