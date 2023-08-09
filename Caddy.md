# Preventing Git repository exposure in Caddy

If you are using [Caddy web server](https://caddyserver.com), add the following directive to your `Caddyfile`
file:

```caddy
respond /.git* 403
```

If you want to return a `404` HTTP status code instead of `403`, use the following instead:

```caddy
respond /.git* 404
```

Don't forget to restart Caddy after making the change, e.g. on Debian:

```bash
sudo systemctl restart caddy
```
