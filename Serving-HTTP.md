`xs serve` has an optional built-in HTTP server.

This will serve a local store, and expose a HTTP interface on localhost:5007

```
xs serve ./store --http :5007
```

You can then make a request to this endpoint:

```
curl -s localhost:5007
```

This will put an event that looks like this on the event stream:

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

You can then manually respond to this event by appending a response event:

```
% echo '<h1>hai</h1>' | xs append ./store --meta '{
  "request_id": "03cp38qrua78v15fkmiaq6baz",
  "status": 200,
  "headers": {
    "Content-Type": "text/html"
  },
  "more": false
}' --topic http.response
```

Once the response is appended, the HTTP server will process it and send the following response back to the client:

```
HTTP/1.1 200 OK
Content-Type: text/html

<h1>hai</h1>
```

This is the shape of the `http.response` topic meta data:

- `request_id`: A unique identifier that corresponds to the incoming HTTP request (required).
- `status`: The HTTP status code to return (optional, defaults to 200 if not provided).
- `headers`: A map of response headers (optional).
- `more`: A flag indicating if more data will follow (optional, defaults to `false`).