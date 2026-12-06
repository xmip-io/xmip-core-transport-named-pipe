# xmip-core-transport-named-pipe

Named pipe transport: the oldest way two processes on one machine hand each other bytes without a port, the kernel carrying them with no network stack between. On Windows it is the object under `\\.\pipe\`, which the BizTalk and MSMQ era used between services on one machine; on Unix it is a FIFO (first in, first out), a special file `mkfifo` makes. One connection is one Stream: a Receive Location makes its pipe and takes one connection to its end; a Send Location opens the pipe, writes the Stream and closes, which is how the receiver knows the Stream is whole. The origin URI (Uniform Resource Identifier) is the pipe's name, `pipe://./orders` for `\\.\pipe\orders` and `pipe:///run/xmip/orders` for a FIFO. A technology of [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

## The pipe

The pipe is `net::pipe`'s in
[xmip-core-library-net](https://github.com/xmip-io/xmip-core-library-net), the
estate's one, which a node's local endpoint makes its pipe through too: one
writer is exactly one connection, and an accept returns only once a writer has
connected. A Location's address is a bare name, under `\\.\pipe\` on Windows
and in the temporary directory on Unix, or a path as it is; a send target is
the same, bare or after `pipe://` (read by `net::Target`).

- **On Windows** the pipe is its maker's, the system's and the
  administrators'; it refuses clients from another machine, waits for a
  writer on the system's event, and names the writer's process
  (`named-pipe.client-process-id`).
- **On Unix** it is a FIFO, its owner's alone, made on a path claimed through
  `net::socket_file`, the one claim of a path a listener binds (ADR-0018,
  amendment 2026-11-19): `<path>.lock` is held while the pipe is made, and
  removed with it. Another Location holding the path, or a file of another
  kind there, which is kept, refuses the Location as its node starts, naming
  the path. A FIFO a stopped one left is made anew, and only the Location's
  own FIFO goes with it.

A Receive Location makes its pipe as it is opened (`Configured::listening`)
and keeps it (`transport::kept::Kept`): a writer that opens it between two
receives waits for the next, within the Location's `timeout`. A writer that
writes nothing is a Stream of nothing on both systems. A pipe is not an
artifact anyone claims: one writer at a time is what the object already is.

## Acknowledgement

Acceptance is at-most-once here. The writer's close ends the Stream and a pipe
carries no reply, so the writer is gone before the receive cycle ends and
nobody is told how it ended. The body is the connection, read to its end as the
runtime asks, never whole in memory.

A send writes the Message to the pipe as it is read from the Ledger, a piece at
a time, never whole in memory (`Sending::Streamed`).

## Security

- **The wire.** The host's, on receive and on send: the kernel carries the
  bytes, and who may open the pipe is the operating system's to say, the
  pipe's security descriptor on Windows and the FIFO's mode on Unix.
- **What it presents.** Nothing, so a named pipe Location naming a secret is
  refused as its node starts. On Windows the writer's process travels with
  each arrival for the identity gates.
- **Not spoken yet.** Nothing: neither the Windows pipe nor the FIFO defines
  a protection beyond the host's (open problem 278).

## The declaration

`src/declaration.rs` declares the setting and the scheme `pipe`, which `Configured` reads; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration). It is the same on every operating system, the Windows pipe and the Unix FIFO alike.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `timeout` | receive | optional | how long a made pipe waits for a writer; unbounded when unset |

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
