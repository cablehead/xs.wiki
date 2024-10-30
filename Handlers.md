Handlers in `xs` have a chance to process all frames that are appended to the
store.

## Registering a Handler

To create a handler, append a frame with the topic `<handler>.register` that has
a Nushell closure as the content of the frame.

The default type of handler is stateless. The closure is called with each frame
appended to the stream as its input.

TODO: I think the closure should take the frame as an argument, not rely on
`$in`.

```nushell
{||
    let $frame = $in
    $"Got frame: ($frame)"
} | .append --topic my-topic.register
```

Handlers have full access to every event in the stream, so filtering within the
handler is key to ensuring that it only responds to the events you care about. A
typical approach is to check the event's topic or content and decide whether or
not to process it. For example, in a Discord bot, the handler might look for
specific message events and discard others, as shown in this example:

```nushell
let frame = $in
if $frame.topic != "discord.ws.recv" { return }
let message = $frame | .cas $in.hash | from json
if $message.op != 0 { return }
if $message.t != "MESSAGE_CREATE" { return }
```

### Metadata Options for Handler Configuration

When registering a handler, you can include metadata to define its behavior more
precisely. Here are the metadata options available:

| Field           | Type                        | Description                                                                                                           |
| --------------- | --------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `stateful`      | `Option<bool>`              | If `true`, the handler maintains state that is updated with each frame it processes. Default is `false`.              |
| `initial_state` | `Option<serde_json::Value>` | Provides the initial state for stateful handlers. Should be a JSON structure representing the starting state.         |
| `pulse`         | `Option<u64>`               | Defines an interval (in milliseconds) for heartbeat signals in stateful handlers. Used to maintain active processing. |
| `start`         | `Option<StartDefinition>`   | Specifies a starting point for the handler in the stream. Options: `{ head: String }` to start from a specific frame. |

Example of configuring metadata for a stateful handler with initial state and a
custom heartbeat interval:

```nushell
% {|state| ... TBD} | .append --topic counter.register --meta {
  stateful: true
  initial_state: { "counter": 0 },
  pulse: 5000
}
```

### Return values for Stateless Handlers

Empty return values are ignored.

For non-empty return values, an `ephemeral` frame is appended to the stream with
the topic `<handler>` (without the `.register` suffix). The return value is
stored as the content of the frame, and the metadata of this frame is
structured:

- **`handler_id`**: The scru128 of the handler that generated the return value.
- **`frame_id`**: The scru128 of the frame that triggered the handler.

TBD: why is this frame ephemeral? Should that be configurable? Is _always_
generating this frame a good idea?

## Creating a Stateful Handler

A stateful handler can maintain state that evolves as it processes frames. To
create a stateful handler, you include an initial state in the metadata when
registering the handler:

```nushell
% {|state| ... TBD} | .append --topic counter.register --meta {
  stateful: true,
  initial_state: { "counter": 0 }
}
```

This handler keeps track of a `counter` that increments with each frame, and the
state is persisted within the store.

**Return Value Handling**: TBD...

## Replacing a Handler

Handlers can be replaced by registering a new handler for the same topic. When a
new handler is registered, the old handler is automatically unregistered.
