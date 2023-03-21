# Preventing Git repository exposure in nginx

If you are using the [nginx HTTP server](https://nginx.org), add the following `location` directive to your
`nginx.conf` file:

```nginx
location ~ /\.git {
    deny all;
}
```

Don't forget to restart nginx after making the change, e.g. on Debian:

```bash
sudo systemctl restart nginx
```
