# Event Handlers in `xs`

Event handlers in `xs` have a chance to process all events that flow through the
event stream.

## Defining an Event Handler

To create an event handler, append a frame with the `.register` topic and
include a Nushell closure with the logic that defines the handler’s behavior.

```bash
% echo '{|| "Handled event" }' | xs append ./store --topic my-topic.register
```

## Filtering and Processing Events

Handlers have full access to every event in the stream, so filtering within the
handler is key to ensuring that it only responds to the events you care about. A
typical approach is to check the event's topic or content and decide whether or
not to process it. For example, in a Discord bot, the handler might look for
specific message events and discard others, as shown in this example:

```nu
let frame = $in
if $frame.topic != "discord.ws.recv" { return }
let message = $frame | .cas $in.hash | from json
if $message.op != 0 { return }
if $message.t != "MESSAGE_CREATE" { return }
```

## Creating a Stateless Handler

A stateless handler simply processes each event independently, without needing
to maintain any memory between events. You can create a stateless handler by
omitting any state-tracking logic when defining the closure. For example:

```bash
% echo '{|| if $in.topic != "discord.ws.recv" { return } "Handled event" }' | xs append ./store --topic discord.register
```

**Return Value Handling**: TBD...

## Creating a Stateful Handler

A stateful handler, on the other hand, maintains a state that evolves as it
processes more events. This is useful for situations where you need to
accumulate data or track ongoing information, such as counting occurrences or
managing a session state. To create a stateful handler, you include an initial
state in the metadata when registering the handler:

```bash
% echo '{|state| state.counter += 1; state }' | xs append ./store --topic counter.register --meta '{
  "stateful": true,
  "initial_state": { "counter": 0 }
}'
```

This handler keeps track of a `counter` that increments with each relevant
event, and the state is persisted within the store.

**Return Value Handling**: In a stateful handler the closure's output is both
used to determine the immediate response to the event and also to modify the
state that will be passed into subsequent events. This allows the handler to
adapt its behavior over time by remembering the outcomes of previous events.

### Replace a Handler

Handlers in `xs` can be replaced by registering a new handler for the same
topic. When a new handler is registered, the old handler is automatically
unregistered.
