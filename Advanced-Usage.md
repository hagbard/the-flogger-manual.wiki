For working code examples for advanced usage, see [AdvancedExamples.java].

## Metadata, Contexts and Scopes

Apart from basic logging and rate limiting, Flogger provides several advanced mechanisms for
improving the value of log statements. While each of these has some value on its own, it is
when they are used together that they have the most impact.

### Simple Metadata

The first mechanism is `Metadata`, which provides a way to pass structured data to the backend. This
allows for additional context to be passed to log statements, which can be emitted as part of the
log output or used to control behaviour in a compatible logger backend.

To add your own metadata to a log statement, call `with(key, value)` as part of your log statement.

Each metadata value is associated with a strongly typed `MetadataKey` instance, and the keys
unambiguously identify the metadata to logger backends. Keys which are not known to a logger
backend should generally be emitted as part of the log statement (this is the default behaviour for
an unknown key).

In fact, you've already seen `Metadata` at work, it's used for methods such as `withCause()` and
`withStackTrace()`, as well as any rate limiting. However, there are many more uses for it and when
combined with a metadata aware backend, it's a very powerful mechanism.

The [associated example code][AdvancedExamples.java] has some useful examples of defining and
using metadata.

### Logging Contexts

On its own, supplying metadata to a log statement at the log site is somewhat useful, but it still
leaves the user needing to augment many log statements and doesn't fix the problem of how to add
context to log statements in code you don't own.

To address this, Flogger provides the `ScopedLoggingContext` mechanism, which allows a block of
code to be surrounded with a scope, which propagates metadata and other information to every log
statement in the scope.

The logger context mechanism is based on Google's `gRPC` context library. Building logging contexts
on top of an existing context mechanism allows existing code using that library to seamlessly
get the advantages of logger contexts.

This means contexts can be nested and propagated between threads easily. When contexts are
nested, the metadata they carry is merged such that any log statements will see the combined
metadata for all the contexts they are in. For situations where order matters, contexts are
ordered from outermost to innermost and any metadata added at the log-site is "last".

To run a task with a new logging context, use the static factory methods in
`ScopedLoggingContexts`:

```java
ScopedLoggingContexts.newContext().run(mySubTask(...));
```

Other methods allow you to easily return values or create contexts explicitly for use with
try/catch blocks or when explicit lifecycle management is needed.

### Scoped Metadata and Tags

The best way to attach metadata to a context, is to do so when the context is built:

```java
ScopedLoggingContexts.newContext().withMetadata(TASK_KEY,value).run(mySubTask(...));
```

If the metadata you wish to add consists of no more than a simple key/value pair which you
simply wish to appear in log statements, you can also use the `Tags` mechanism to achieve this.

```java
ScopedLoggingContexts.newContext().withTags(Tags.of("label","value")).run(mySubTask(...));
```

The `Tag` mechanism records all the unique key-value pairs with which a context was tagged. It
does not permit rewriting existing values and does not preserve the order in which tags were
applied.

Using tags is easier than creating metadata keys, but it's less structured and only intended for
modifying log statements rather than modifying logging behavior.

Since tags use strings for keys, a tag is not uniquely defined by its label, so to avoid
accidentally "overwriting" tag values, the tags mechanism merges tags with the same key rather
than overwriting them.

This means that if the tags `{"foo" => "bar"}` and `{"foo" => 23}` are added to contexts, then
the tags applied to a log statements are `{"foo" => ["bar", 23]}`. This even applies to boolean
tags, and it is possible to have the tags `{"flag" => [false, true]}`. While this may feel odd
at first, it guarantees there's never any risk of confusion if two bits of code accidentally use
the same label for their tags, since all tags are preserved.

### Explicit Lifecycle Control

In cases where tasks are conditionally modified after creation, you can also modify an
existing context. Consider a simple callback object for some managed task lifecycle:

<!-- @formatter:off -->
```java
  @Override
  public void start(Runnable task) {
    // Installs the context in the current thread.
    this.context=ScopedLoggingContexts.newContext().withMetadata(TASK_KEY,value).install();
    super.start(task);
  }

  @Override
  public void enableDebugging() {
    this.context.addTags(Tags.of("session_id", getDebugId()));
  }

  @Override
  public void close() {
    super.close();
    this.context.close();
  }
```
<!-- @formatter:on -->

### Log Level Control

Contexts are also able to control the log level for logging, including "forcing" additional log
statements to be emitted. This is a very powerful debugging technique since it permits the
targeted debugging within a single execution of a task. Combined with the ability to add a
per-invocation identifier via metadata, this lets you easily control logging to suit your
debugging needs.

> **Note**
> When a log statement if forced, it bypasses all rate limiting and sampling thresholds,
> ensuring that every log statement encountered is emitted. This even applies to log
> statements which would have been emitted normally anyway.

<!-- @formatter:off -->
```java
  private static final LogLevelMap DEBUG_LEVELS =
      LogLevelMap.builder()
          // By default everything at FINE or above is forced (including INFO etc.) even if they 
          // would normally be emitted. This ensures we don't lose anything to rate limiting.
          .setDefault(Level.FINE)
          // We are particularly interested in SomeClass.class so give it a lower level.
          .add(Level.FINEST, SomeClass.class)
          .build();

  public Result doTask(Request request) {
    if (isDebugEnabled(request)) {
      // Enable more logging and add the debug ID to all log statements emitted.
      return ScopedLoggingContext.newContext()
          .withTags(Tags.of("debug_id", request.getDebugId()))
          .withLogLevelMap(DEBUG_LEVELS)
          .call(() -> execute(request));
    } else {
      // Execute the task as normal with standard log output.
      return execute(request());
    }
  }
```
<!-- @formatter:on -->

## Log Aggregation

### Common Use Cases

### Scope Providers and Per Request Logging

### Caveats and Limitations

## Custom Formatting

## Procedural Metadata

### Grpc Context Propagation

As mentioned above, logging contexts are based on the Google `gRPC context` library. This library
is part of the broader `gRPC` framework and provides the underlying mechanism for propagating
logging contexts between threads, but this does not happen by default.

Without integrating `gRPC contexts` into your system, a thread started from inside a logging
context will not have the logging contexts propagated to it. To have contexts propagated to
other threads, you must use the `gRPC context` API wherever threads are created.

The [gRPC Context API](https://grpc.github.io/grpc-java/javadoc/io/grpc/Context.html) is simple to
use and lets you easily wrap `Runnable`s, `Callable`s and `Executor`s to propagate contexts
properly.

> **Note**
> While the `gRPC context` mechanism can be used in isolation, there are also a lot of potential
> benefits in using the general `gRPC` mechanism in your projects.

[AdvancedExamples.java]: https://github.com/hagbard/the-flogger-manual/blob/main/src/main/java/net/goui/flogger/examples/AdvancedExamples.java
