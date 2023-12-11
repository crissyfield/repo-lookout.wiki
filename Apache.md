# Preventing Git repository exposure in Apache

## With access to the `https.conf` file

If you are using the [Apache HTTP server](https://httpd.apache.org), add the following `DirectoryMatch`
directive to your `httpd.conf` file:

### Apache 2.4

```apache
<DirectoryMatch "/\.git">
    Require all denied
</DirectoryMatch>
```

### Apache 2.2

```apache
<DirectoryMatch "/\.git">
    Deny from all
</DirectoryMatch>
```

> [!NOTE]
> Don't forget to restart Apache after making the change, e.g. on Debian:
> 
> ```bash
> sudo systemctl restart apache2
> ```

## Without access to the `https.conf` file

If you are using the [Apache HTTP server](https://httpd.apache.org) on a shared host, add the following directives to you local `.htaccess` file:

```apache
RewriteEngine On
RewriteRule ^\.git - [F]
```