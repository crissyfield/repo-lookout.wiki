# Preventing Git repository exposure in Caddy

If you are using [Caddy web server](https://caddyserver.com), add the following directive to your `Caddyfile`
file:

```caddy
respond /.git* 403
```

Don't forget to restart Caddy after making the change, e.g. on Debian:

```bash
sudo systemctl restart caddy
```
