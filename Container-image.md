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

Since this will be publicly accessible, we'll protect access to the PoP with SidePro's convenient basicAuth.

```bash
# generate a random password and put it on our clipboard
$ pwgen 15 1 | bp
$ bp
eichajauxeiGu3a

# encode for basicAuth
$ bp | htpasswd -ni xs | bp
$ bp
xs:$apr1$hnvIIgGG$wsQ5oFD/z14kU3e8K2NiK/
```

Create a folder: `my-quick-xs` in a convenient location, and then add a `sidepro.yml` to this folder. Replace the `basicAuthHtpasswd` with the one generated above.

```yaml
name: my-quick-xs
configuration:
    environment:
        XS_START: "xs serve ./store --expose 0.0.0.0:8080"
    appchart: standard
    settings:
        basicAuth: "true"
        basicAuthHtpasswd: "xs:$apr1$hnvIIgGG$wsQ5oFD/z14kU3e8K2NiK/"
origin:
    container: ghcr.io/cablehead/xs@sha256:c40adeb3db8dd4e8569f474258ce6012b94d9d513fdd025c5719b041cbb1db48
```

🥁

```
$ sidepro push
Namespace: andy-beta
> Using manifest file: sidepro.yml
Check if application exists on the server... failed
Application Deployment Manifest:

  ┌─────────────────┬──────────────────────────────────────────────────────────────────────────────────────────────┐
  │ Name            │ my-quick-xs                                                                                  │
  ├─────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Namespace       │ andy-beta                                                                                    │
  ├─────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────┤
  │ App Chart       │ standard                                                                                     │
  ├─────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Environment     │ - XS_START: xs serve ./store --expose 0.0.0.0:8080                                           │
  ├─────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Settings        │ - basicAuth: true                                                                            │
  │                 │ - basicAuthHtpasswd: xs:$apr1$hnvIIgGG$wsQ5oFD/z14kU3e8K2NiK/                                │
  ├─────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────┤
  │ Container Image │ ghcr.io/cablehead/xs@sha256:c40adeb3db8dd4e8569f474258ce6012b94d9d513fdd025c5719b041cbb1db48 │
  └─────────────────┴──────────────────────────────────────────────────────────────────────────────────────────────┘

? Ready to deploy? (will deploy automatically in 5 seconds...) yes
Creating application... done
Validating application chart values... done
Deploying application... done

Application my-quick-xs successfully deployed!

Routes:
- https://my-quick-xs-andy-beta.platform.beta.sidepro.app
? Open the route my-quick-xs-andy-beta.platform.beta.sidepro.app in the browser? no
? Save changes to the manifest file to sidepro.yml? no
```

You now have your own temporary, personal event stream you can access from anywhere!

Note again we use our randomly generated password:

```bash
$ curl https://xs:eichajauxeiGu3a@my-quick-xs-andy-beta.platform.beta.sidepro.app
{"topic":"xs.start","id":"03ctgep5ikz4jv1jkrziv8pno","hash":null,"meta":{"expose":"0.0.0.0:8080"},"ttl":null}
```

You'll want to use the `xs` Nushell module wrapper though:

```nushell
$ use xs.nu *
# point to our remote store
$ $env.XSPWD = "https://xs:eichajauxeiGu3a@my-quick-xs-andy-beta.platform.beta.sidepro.app"

$ "what will we stream, today?" | .append lets-go

~/s/03B..PLM/xs $ "what will we stream, today?" | .append lets-go
───────┬─────────────────────────────────────────────────────
 topic │ lets-go
 id    │ 03ctggxtybig2h89w79h44vd1
 hash  │ sha256-GBKOv7PSvq2ushqMV5bud/3Z41CmE6aEliWuBpfEgB0=
 meta  │
 ttl   │ forever
───────┴─────────────────────────────────────────────────────
~/s/03B..PLM/xs $ .cat
─#─┬──topic───┬────────────id─────────────┬────────────────────────hash─────────────────────────┬──────────meta───────────┬───ttl───
 0 │ xs.start │ 03ctgep5ikz4jv1jkrziv8pno │                                                     │ ────────┬────────────── │
   │          │                           │                                                     │  expose │ 0.0.0.0:8080  │
   │          │                           │                                                     │ ────────┴────────────── │
 1 │ lets-go  │ 03ctggxtybig2h89w79h44vd1 │ sha256-GBKOv7PSvq2ushqMV5bud/3Z41CmE6aEliWuBpfEgB0= │                         │ forever
───┴──────────┴───────────────────────────┴─────────────────────────────────────────────────────┴─────────────────────────┴─────────
~/s/03B..PLM/xs $ .cat | last
───────┬─────────────────────────────────────────────────────
 topic │ lets-go
 id    │ 03ctggxtybig2h89w79h44vd1
 hash  │ sha256-GBKOv7PSvq2ushqMV5bud/3Z41CmE6aEliWuBpfEgB0=
 meta  │
 ttl   │ forever
───────┴─────────────────────────────────────────────────────
~/s/03B..PLM/xs $ .cat | last | .cas
what will we stream, today?
```
