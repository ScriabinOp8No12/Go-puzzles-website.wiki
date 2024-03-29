Renew certbot steps. 1. Stop nginx, 2. Renew certificates for certbot, 3. Start nginx again

```
sudo systemctl stop nginx
```

```
sudo certbot renew
```

```
sudo systemctl start nginx
```

Verify certificates are functional, and nginx server has restarted:

```
sudo certbot certificates
```

```
sudo systemctl status nginx
```
