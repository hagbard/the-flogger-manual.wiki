The Flogger Manual
==================

How to use Flogger effectively to improve debugging and code maintainability.

* [Background](background.md)
    * Motivation and History
        * Why Did Google Need Flogger?
        * Benefits of a Unified Logging API
    * API Design Choices
        * Fluent API Choices
        * Instantiating Loggers
        * Platform and Initialization

* [Installing Flogger](installation.md)
    * Maven Dependencies
    * Choosing Your Backend

* [Basic Usage](basic_usage.md)
    * Hello World
    * Rate Limiting
    * Tags and Metadata
        * Custom Metadata Keys

* [Advanced Usage](advanced_usage.md)
    * Contexts and Scopes
        * Scoped Tags and Metadata
        * Log Level Control
        * Grpc Context Propagation
    * Log Aggregation Via "per()"
        * Common Use Cases
        * Scope Providers and Per Request Logging
        * Caveats and Limitations
    * Custom Formatting
    * Procedural Metadata Keys

* [Writing a new backend](new_backend.md)
    * Backend API and Principles
    * Message Formatting and Metadata Handling
    * Custom Behaviour via Metadata
    * Multiple Logging Backends

* [Writing a New Fluent Logger](new_logger.md)
    * Pros and Cons
    * Creating a New Format Syntax
    * Extending the API

* [Advanced How To](howto.md)
    * Per Request Logging Configuration
    * Structured Logging

Copyright 2023; David Beaumont