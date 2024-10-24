### Event Handlers in `xs`

Event handlers in `xs` are designed to listen for specific topics in the event
stream and execute a defined closure in response. This enables reactive
workflows, where actions are triggered automatically based on the content of new
frames in the stream.

#### Defining an Event Handler

To create an event handler, you need to register it by appending a frame to the
store with a topic ending in `.register`. This frame should include a closure in
its content, which will define the handler's behavior. For example:

```bash
% echo '{|| "Handled event" }' | xs append ./store --topic action.register
```

This registers a handler for the `action` topic. Once registered, the handler
will listen for any new frames that match `action` and execute the closure each
time a new event is appended.

#### Stateless and Stateful Handlers

Handlers can be either **stateless** or **stateful**:

- **Stateless handlers** react to individual events without keeping any memory
  of previous events. These are ideal for simple actions that don't require
  persistent context.

- **Stateful handlers** maintain a state that evolves with each event. This is
  useful when the handler needs to remember information across events, such as
  maintaining a counter or accumulating data. You can define the initial state
  when registering the handler:

```bash
% echo '{|state| state.counter += 1; state }' | xs append ./store --topic counter.register --meta '{
  "stateful": true,
  "initial_state": { "counter": 0 }
}'
```

The state is stored alongside the event stream, allowing the handler to resume
with its last known state upon subsequent events.

#### Handling Events

When an event is appended to the store, the corresponding handler is triggered
based on the topic. The event is passed as input to the handler, and the closure
processes the frame. The output of the handler can either be persisted in the
store or used in real-time applications, such as updating the UI or triggering
external API calls.

For example, when a new frame is appended to the `counter` topic, the stateful
handler increments the counter and stores the updated state in the event stream.
The frame might look like this:

```bash
% xs append ./store --topic count.me
```

Once this event is processed by the handler, it updates the counter and appends
the new state as a new frame in the event stream.

#### Registering and Unregistering Handlers

Handlers are registered by appending frames with the `.register` suffix, and
they can be automatically unregistered when a new handler is registered for the
same topic. This ensures that only one handler per topic is active at any time.
When a new handler is registered, the previous handler receives an
`unregistered` event, allowing for proper cleanup or graceful shutdown if
needed.
