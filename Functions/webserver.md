To make viewing of certain information heavy scripts easier, salmon offers
a webserver that presents a pretty view of and allows for visual manipulation
of some data. This webserver runs on localhost, and does not reveal an
interface to the rest of the internet. Because of this, there are certain extra
steps which must be taken to view them on your computer if you are running this
remotely.

## Accessing over SSH

SSH conveniently lets you forward ports on your own computer to ports on a remote
server. If you are SSHing into your remote server and wish to use the web server,
you will need to modify your SSH command. We will use the `-L` flag to forward
the port. If your salmon webserver is running on port `55110` and you want to bind
it to port `8080`, your ssh command should look something like: `ssh -L 8080:127.0.0.1:55110 user@host`. You will then be able to access the webserver
on 127.0.0.1:8080 when SSHed into the remote host. If you do change the port
number for your local connection, you will also need to set the `WEB_HOST`
configuration option to reflect that change, since the default there assumes
you are running it on port `55110`.

## Setting up reverse proxies

SSH port forwarding should be enough for most people, but if you wish to reverse
proxy salmon through another web server like Nginx or Apache, read the following.

Since the domain that the site is now hosted on will not be 127.0.0.1, you must
set the `WEB_HOST` configuration option to reflect your domain. It should not have
a trailing slash.

### nginx

For the rest of this section, `$Domain` refers to your domain name.

This config below redirects all http traffic to https, because it is 2018. Get your cert
from LetsEncrypt. The last two lines in the configuration file below with the certs are
commented out because `certbot blah blah -d salmon.$Domain --nginx` will do this step for
you.

Make sure with your registrar's DNS settings that salmon.\$domain forwards to the right
IP, or set up a wildcard forward for all subdomains if you care for that and be done for
the future with any new subdomains

The following block should go as a file in the `/etc/nginx/sites-available` folder. It
can be named anything, but let's name it `salmon`. You must symlink the file in
`sites-available` to `sites-enabled` to have nginx use it; you can do so with `sudo ln -s /etc/nginx/sites-available/salmon /etc/nginx/sites-enabled/salmon`. After, check syntax
with `sudo nginx -t` and if all went well, run `sudo nginx -s reload` or `sudo systemctl restart nginx` depending on how you are running it.

Generate your SSL cert with `certbot --nginx -d salmon.$Domain` and reload Nginx again
for good measure.

```nginx
# begin request
 server {
    if ($host = salmon.$domain) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

   listen 80;
   listen [::]:80;
   server_name salmon.$domain;
   return 302 https://$server_name$request_uri;

}

 server {
   listen 443 ssl http2;
   listen [::]:443 ssl http2;
   server_name salmon.$domain;
   proxy_buffering off;

   add_header X-Content-Type-Options nosniff;
   add_header X-XSS-Protection "1; mode=block";
   add_header Strict-Transport-Security "max-age=31536000; includeSubdomains;";
   add_header Referrer-Policy strict-origin;

   real_ip_header X-Forwarded-For;

   location / {
     proxy_pass http://localhost:55110;
     proxy_http_version 1.1;
     proxy_pass_header Authorization;
     proxy_set_header Host $host;
     proxy_set_header Upgrade $http_upgrade;
     # proxy_set_header Connection $connection_upgrade;
     proxy_set_header X-Real-IP $remote_addr;
     proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
     proxy_set_header Connection "";
     proxy_buffering off;
     client_max_body_size 0;
     proxy_read_timeout 36000s;
     proxy_redirect off;
     }
#    ssl_certificate /path/to.your/fullchain; # managed by Certbot
#    ssl_certificate_key /path/to/your/privkey.pem; # managed by Certbot
}
```

## Nginx config using the location block

If you already have a functioning web server configuration and don't want to set up a
subdomain for salmon, you can proxy salmon by setting it up as a location block to an
existing domain. This will allow it to be accessed from a `/salmon` location block.

The following configuration options must be set:

- `WEB_HOST = 'http://mydomain.tld/salmon'`
- `WEB_STATIC_ROOT_URL = '/salmon/static'`

Then append this to your nginx configuration:

```nginx
   location /salmon/ {
       proxy_pass http://127.0.0.1:55110/;
       error_log /var/log/nginx/error-salmon.log;
   }
```
