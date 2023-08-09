# Preventing Git repository exposure in Apache

If you are using the [Apache HTTP server](https://httpd.apache.org), add the following `DirectoryMatch`
directive to your `httpd.conf` file:

```apache
<DirectoryMatch "^/.*/\.git/">
    Deny from all
</DirectoryMatch>
```

If you want to return a `404` HTTP status code instead of `403`, also add the following line:

```apache
RedirectMatch 404 ^/.*/\.git/
```

Don't forget to restart Apache after making the change, e.g. on Debian:

```bash
sudo systemctl restart apache2
```
