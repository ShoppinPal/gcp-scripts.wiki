# Setup Nginx

## Install Nginx

1. Update apt

    ```
sudo apt-get update
    ```
1. Install nginx

    ```
sudo apt-get install nginx
    ```

## Install SSL-Certificate 
1. Get SSL-Certificate from provider.
1. Save **.key** and **.pem** in server
    * ex: `/etc/nginx/ssl`
1. Add a new virtual host or edit default
  1. vim `/etc/nginx/sites-available/default`
  2. Redirect http traffic to https

    ```
server {
    listen 80;
    return 301 https://$host$request_uri;
}
    ```
