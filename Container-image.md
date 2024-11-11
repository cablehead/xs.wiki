You can use docker to server an instance of `xs` like this:

```bash
docker run -e XS_START="xs serve ./store --expose 0.0.0.0:8080" -p 8080:8080 ghcr.io/cablehead/xs:latest
```

`xs` should now be available on `localhost:8080`

```bash
curl localhost:8080  # will pull the event stream

# the `xs` cli doubles as a HTTP client
xs cat :8080

# append to the stream
echo "foo" | xs append :8080 a-topic  # or echo "foo" | curl -d @- localhost:8080/a-topic
```

## deploying on [SidePro](https://sidepro.cloud)

You can deploy `xs` as an app on SidePro. Note SidePro apps are ephemeral, so this is only suitable for adhoc streams want to make available on a public PoP temporarily.