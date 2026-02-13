# Kernel Services For Direct I/O Into And Out Of Vats

This document outlines a strawman design for providing vats with an optional
capability to handle user textual input and output in order to support a command
line REPL from inside a vat. The scope of this design is deliberately limited,
but is intended to be more extensible so that we can add support for additional
use cases in the future; some of these extensibility points will be given in the
design.

## What's Needed

There are three components that we need to cover in this design:

- How the I/O API will be presented to a vat for it to use
- How the I/O capabilities themselves and the allowed accesses to them will be
  configured
- How the kernel will communicate with external entities to actually determine
  what goes in and out

### The Vat's View

The foundational building block will be the existing kernel services
mechanism. A configured I/O channel will be presented to a vat as a kernel
services object, with two methods:

#### `async read<T>(): Promise<T | null>`

returns the next available piece of input arriving on the associated channel,
or `null` if the channel has disconnected or has reached the end of its input stream.

The type `T` of the input returned will vary depending on the nature of the
channel. For a channel associated with a CLI, this would normally be a `string`
containing a line of input, but other possibilities include a `string` containing
an arbitrary chunk of character input (i.e., not necessarily a single line), a
`char` array, or a `Uint8Array` of raw bytes.

If the associated channel is output only, `read` will instead throw an error.

#### `async write<T>(value: T): Promise<void>`

causes `value` to be emitted as the next unit of output on the associated
channel.

The type `T` will vary depending on the nature of the channel. For a channel
associated with a CLI, this would be a `string` that would be output followed by
a newline. Other kinds of channels might plausibly accept a `string` that would
be output by itself, a `char` array, or `Uint8Array`.

If the associated channel is input only, `write` will instead throw an error.

### The Kernel's View

The `ClusterConfig` type will be extended to include a new, optional property `io`:

`io: Record<string, IOConfig>`

where

```
type IOConfig = IOSpec & {
  direction?: 'in' | 'out' | 'inout';
  unit?: 'line' | 'string' | 'chars' | 'bytes';
}

type IOSpec = ConsoleIOSpec | SocketIOSpec | FileIOSpec;

type ConsoleIOSpec = {
  type: 'console';
};

type ListenIOSpec = {
  type: 'listen';
  hostport: string;
};

type NetworkIOSpec = {
  type: 'network';
  hostport: string;
}

type FileIOSpec = {
  type: 'file';
  path: string;
};

type SocketIOSpec = {
  type: 'socket;
  path: string;
};
```

This new `io` property describes one or more named I/O channels. The name is
used in the `services` property to specify that the channel should be given to
the cluster's bootstrap vat as a kernel service.

Within the `IOConfig` object:

`direction` indicates the directionality of the I/O channel:

- `"in"` -- input only

- `"out"` -- output only

- `"inout"` -- bidirectional

It is optional and defaults to `"inout"` if omitted.

`unit` indicates how each unit data sent or received over the channel is to be
framed and formatted:

- `"line"` -- a line of text sans the terminating newline (which will be removed
  on read and added on write)

- `"string"` -- an arbitrary number of Unicode characters encoded into a
  JavaScript (UTF-16) string

- `"chars"` -- an arbitrary number of Unicode characters encoded into a `char`
  array

- `"bytes"` -- a sequence of raw bytes represented as a `Uint8Array`

It is optional, with the default depending on the channel type: `"string"` for
`"file"`, `"line"` for everything else.

`type` indicates what kind of I/O channel this is:

- `"console"` -- reads from the kernel's `stdin` and writes to the kernel's
  `stdout`

- `"network"` -- establishes an outbound TCP connection to the host and port
  indicated by the `hostport` property and then reads from and writes to the
  resulting socket

- `"listen"` -- accepts an inbound TCP connection on the host and port number
  indicated by the `hostport` property and then reads from and writes to the the
  resulting socket (note: although the socket listener abstraction allows for
  multiple connections, for the purposes of this API I think it makes more sense
  to only allow one connection at a time

- `"socket"` -- accepts an inbound connection on a domain socket indicated by
  the pathname in the `path` property and then reads from and writes to the
  resulting connection

- `"file"` -- reads from or writes to the file designated by the `path`
  property; does not support bidirectional I/O

If the kernel encounters an error attempting to establish the configured
channel, the corresponding kernel service object will still be created and
provided to the vat, but the first attempt to invoke `read` or `write` on the
service object will throw an error with the same type and message as was the
cause of the failure (though without the same error stack).

### On Actually Implementing This

This is a fairly featureful design. For an MVP, I don't think we need all the
features. Some features might never be needed (for example, I'm a already a
little skeptical of the `"file"` I/O type, only having added it in the interest
of obsessive completeness), or we may learn from experience that we need them
but in a different form.

For a first cut, I think we only need to support the `"socket"` I/O type and the
`"line"` unit setting. This reduces the scope of work considerably.
