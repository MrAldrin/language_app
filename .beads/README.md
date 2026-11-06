# Local Beads store

See [the operating guide](../docs/beads.md) for explicit store selection,
ownership, native backup and recovery. Prefix: `la`; embedded Dolt mode.

Track only setup files here. The ignored native database and its history are
required for recovery and activation; a code checkout alone is not a task store.
Do not initialize another store in each jj workspace. No task publication or
remote recovery is configured.
