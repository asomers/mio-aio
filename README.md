# mio-aio

A library for integrating file I/O with [mio], using POSIX AIO and kqueue.
File I/O can be seamlessly mixed with network I/O and timers in the same event
loop.

[![Build Status](https://github.com/asomers/mio-aio/workflows/CI/badge.svg)](https://github.com/asomers/mio-aio/actions/workflows/ci.yml)
[mio]: https://github.com/tokio-rs/mio

```toml
# Cargo.toml
[dependencies]
mio-aio = "2.0"
mio = "1.2"
```

## Usage

Each operation is a `mio::event::Source`: `ReadAt`, `WriteAt`, `ReadvAt`,
`WritevAt`, or `Fsync`.  Create one with a constructor such as
`Source::read_at`, register it with `Interest::AIO`, pin it, then call
`SourceApi::submit`.  After `mio`'s `poll` returns the event, call
`SourceApi::aio_return` for the final status.  At that point the kernel has
forgotten about the operation.

# Platforms

`mio-aio` works on FreeBSD.  It does not work on Linux or MacOS.

Unfortunately, Linux includes a poor implementation of POSIX AIO that emulates
asynchronous I/O in glibc using userland threads.  Worse, epoll(2) can't
deliver completion notifications for POSIX AIO.  That means that it can't be
supported by `mio-aio`.  But there's still hope for Linux users!  Linux has a
non-standard asynchronous file I/O API called libaio.  Libaio has better
performance than Linux's POSIX AIO.  It still can't deliver completion
notification throuh epoll(2), however.  What it can do is deliver completion
notification through an eventfd(2).  And epoll can poll an eventfd.  So a Linux
programmer wishing to use `mio` with files could theoretically write a
`mio-libaio` crate that uses one eventfd per reactor to poll all libaio
operations .  Then he could implement a portability layer above `mio`, for
example in `tokio`.

On MacOS AIO only supports notification using signals, not kqueue.  On MacOS
`mio-aio` could theoretically run `aio-suspend` in a separate thread, which
would send completion notification to the main thread's reactor.  Performance
would suffer, however.

# License

`mio-aio` is primarily distributed under the terms of both the MIT license and
the Apache License (Version 2.0).

See LICENSE-APACHE, and LICENSE-MIT for details.
