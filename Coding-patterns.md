# Logging

For logging, the project uses [the `tracing` library](https://docs.rs/tracing/0.1.26/tracing/). You can generate logs using macros like `tracing::warn!`. These macros support structured logging, so you can directly include variables which you want to log, without having to convert them to strings first:

```
// Includes the contents of `buffer` in the log message.
warn!(?buffer, "WriteProgress dropped while buffer was not empty");
```

Additionally, you can use the `tracing::instrument!` TODO

To display logs at runtime, set the `RUST_LOG` environment variable. For example:

```
RUST_LOG=info cargo run smartlog
```

# Error-handling

Most of the project uses [the `eyre` library](https://docs.rs/eyre/0.6.5/eyre/) for error-handling. The `eyre::Result` type allows you to use the `?` operator with nearly any error type.

Stack traces are displayed TODO