# nginx-php-fpm-configs

Production-tested **Nginx + PHP-FPM** example configs for WordPress and other PHP sites, plus a step-by-step checklist for the most common error: **502 Bad Gateway**.

```
nginx/
  wordpress.conf                 server block: HTTPS redirect, PHP, uploads lockdown, static caching
  snippets/php-fpm.conf          fastcgi settings and sane timeouts
  snippets/tls.conf              TLS 1.2/1.3 and OCSP stapling
  snippets/security-headers.conf HSTS (safe rollout) and security headers
  snippets/rate-limit.conf       limit_req zone for login pages
php-fpm/
  example-pool.conf              one pool per site, sized from real memory, slow log and status page
```

Replace `example.com`, the site user and the PHP version, then always test before reloading:

```bash
nginx -t && systemctl reload nginx
php-fpm8.2 -t && systemctl reload php8.2-fpm
```

## 502 Bad Gateway checklist

A 502 means Nginx could not get an answer from PHP-FPM. Work through it in this order:

1. **Read the Nginx error log first.** It usually says exactly what happened:
   ```bash
   tail -n 50 /var/log/nginx/example.com.error.log
   ```
   - `connect() to unix:/run/php/... failed (2: No such file or directory)` → FPM is down or the socket path is wrong
   - `(13: Permission denied)` → socket owner/mode doesn't let Nginx in (`listen.owner`, `listen.mode`)
   - `upstream prematurely closed connection` → the PHP process crashed or was killed
   - `upstream timed out` → that is a **504**, see `fastcgi_read_timeout` and slow log
2. **Is PHP-FPM running?** `systemctl status php8.2-fpm`
3. **Does the socket path match?** `fastcgi_pass` in Nginx must equal `listen` in the pool.
4. **Is the pool full?** Look for `server reached pm.max_children` in the FPM log. Raise `pm.max_children` only if memory allows.
5. **Out of memory?** `dmesg -T | grep -i -E 'oom|killed process'`
6. **Slow requests?** Check the pool's slow log to find the plugin or query.

Full write-up: **[Troubleshoot Nginx 502 Bad Gateway with PHP-FPM](https://arootinshahbazi.com/en/troubleshoot-nginx-502-bad-gateway-php-fpm/)**

## Related articles

- [PHP-FPM Pool Tuning: Set pm.max_children from Real Memory](https://arootinshahbazi.com/en/php-fpm-pool-tuning-max-children-memory/)
- [The PHP-FPM Status Page](https://arootinshahbazi.com/en/php-fpm-status-page/)
- [Nginx Rate Limiting with limit_req](https://arootinshahbazi.com/en/nginx-rate-limiting-limit-req-login-api/)
- [Nginx TLS Settings: Protocol Versions, Ciphers and OCSP Stapling](https://arootinshahbazi.com/en/nginx-tls-protocols-ocsp/)
- [Nginx HSTS and Security Headers, Safely](https://arootinshahbazi.com/en/nginx-hsts-security-headers-safe-rollout/)
- [Nginx as a Reverse Proxy: Headers, Timeouts and WebSockets](https://arootinshahbazi.com/en/nginx-reverse-proxy-headers-timeouts-websockets/)

## License

MIT. Need help with a slow or failing server? [arootinshahbazi.com/en/services](https://arootinshahbazi.com/en/services/)
