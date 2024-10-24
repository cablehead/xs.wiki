`xs serve` comes with an optional built-in HTTP server, allowing you to serve a
local store and expose a HTTP interface on `localhost:5007`.

To get started, run the following command:

```
xs serve ./store --http :5007
```

With the server running, you can make a request to this endpoint, for example
using `curl`:

```
curl -s localhost:5007
```

This request will generate an event that appears on the event stream, and will
look something like this:

```json
{
  "topic": "http.request",
  "id": "03cp38qrua78v15fkmiaq6baz",
  "hash": null,
  "meta": {
    "proto": "HTTP/1.1",
    "method": "GET",
    "authority": "localhost:5007",
    "remote_ip": "127.0.0.1",
    "remote_port": 58871,
    "headers": {
      "host": "localhost:5007",
      "user-agent": "curl/8.7.1",
      "accept": "*/*"
    },
    "uri": "/",
    "path": "/",
    "query": {}
  },
  "ttl": null
}
```

To manually respond to this event, you can append a response event to the store
using the following command:

```
% echo '<h1>hai</h1>' | xs append ./store --meta '{
  "request_id": "03cp38qrua78v15fkmiaq6baz",
  "status": 200,
  "headers": {
    "Content-Type": "text/html"
  }
}' --topic http.response
```

Once the response is appended, the HTTP server processes it and sends back the
corresponding response to the client. It should look like this:

```
HTTP/1.1 200 OK
Content-Type: text/html

<h1>hai</h1>
```

The metadata for the `http.response` topic follows this structure:

- `request_id`: A unique identifier that matches the incoming HTTP request
  (required).
- `status`: The HTTP status code to return (optional, defaults to 200 if not
  provided).
- `headers`: A map of response headers (optional).
- `more`: A flag indicating if more data will follow (optional, defaults to
  `false`).

### Example: Using the `more` Attribute for Streaming Responses

The `more` attribute can be used to control whether additional data is expected
to be sent in response to an HTTP request. This is particularly useful when
implementing features like Server-Sent Events (SSE), where the connection
remains open to stream multiple messages over time.

Here's how you can use the `more` attribute in the context of SSE to manage
streaming data effectively:

1. **Send the initial response with `more: true`:** Start by appending the
   initial response with the `more` flag set to `true`, indicating that further
   data will follow.

```bash
% echo 'data: {"message": "Hello, this is event 1"}' | \
    xs append ./store --meta '{
        "request_id": "03cp38qrua78v15fkmiaq6baz",
        "status": 200,
        "headers": {"Content-Type": "text/event-stream"},
        "more": true
    }' --topic http.response
```

This sends the first event, keeping the connection open:

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream

data: {"message": "Hello, this is event 1"}
```

2. **Continue streaming additional events with `more: true`:** As more events
   are ready, you continue appending responses with `more: true`. This keeps the
   stream active.

```bash
% echo 'data: {"message": "This is event 2"}' | \
    xs append ./store --meta '{
        "request_id": "03cp38qrua78v15fkmiaq6baz",
        "more": true
    }' --topic http.response
```

The client will receive the next event as part of the ongoing stream:

```http
data: {"message": "This is event 2"}
```

3. **Terminate the stream with `more: false`:** When you want to end the stream,
   append a response with `more: false`. This indicates that no further data
   will be sent and closes the connection.

   ```bash
   % echo '' | xs append ./store --meta '{
     "request_id": "03cp38qrua78v15fkmiaq6baz",
     "more": false
   }' --topic http.response
   ```

No additional data is sent, but the client is informed that the stream is
complete, resulting in a clean closure of the connection.
