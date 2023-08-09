# Preventing Git repository exposure in nginx

If you are using the [nginx HTTP server](https://nginx.org), add the following `location` directive to your
`nginx.conf` file:

```nginx
location ~ /\.git {
    deny all;
}
```

If you want to return a `404` HTTP status code instead of `403`, use the following instead:

```apache
location ~ /\.git {
    return 404;
}
```

Don't forget to restart nginx after making the change, e.g. on Debian:

```bash
sudo systemctl restart nginx
```
