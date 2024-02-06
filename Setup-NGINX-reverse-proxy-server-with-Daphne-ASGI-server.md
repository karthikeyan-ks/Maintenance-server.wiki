# Nginx Server Setup for Maintenance Server

These instructions guide you through setting up Nginx with Daphne to deploy and serve your Maintenance Server project.

## 1. Prerequisites

Ensure you have the following packages installed:

```bash
sudo apt update
sudo apt install python3-venv python3-dev libpq-dev postgresql postgresql-contrib nginx curl
```

## 2. Collect Static Files
Move down to the bottom of the file `settings.py`  and add a setting indicating where the static files should be placed. This is necessary so that Nginx can handle requests for these items. The following line tells Django to place them in a directory called static in the base project directory.
Add the following lines to your `settings.py` file in your Django project:

```python
. . .
STATIC_URL = 'static/'

# Default primary key field type
# https://docs.djangoproject.com/en/4.0/ref/settings/#default-auto-field
DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'

import os #Add this line
STATIC_ROOT = os.path.join(BASE_DIR, 'static/') #Add this line
```

## 3. Create a Daphne Service File

Create a new service file for Daphne, let's say `daphne.service`. Place it in the appropriate systemd directory, usually `/etc/systemd/system/`:

```ini
# /etc/systemd/system/daphne.service

[Unit]
Description=Daphne service for WebMaintain
After=network.target

[Service]
User=user
Group=www-data
WorkingDirectory=/home/user/Maintenance-server
Environment="DJANGO_SETTINGS_MODULE=WebMaintain.settings"  # Add this line
ExecStart=/home/user/Maintenance-server/venv/bin/daphne -u /run/daphne/daphne.sock WebMaintain.asgi:application

[Install]
WantedBy=multi-user.target
```

## 4. Provide Necessary Permissions for daphne.sock

To ensure proper functioning of Daphne, you need to set up the necessary directory and permissions for `daphne.sock`. Follow the steps below:

1. **Create the Directory:**
    ```bash
    sudo mkdir /run/daphne/
    ```
   This command creates the `/run/daphne/` directory where Daphne will store its socket file.

2. **Create a Configuration File to apply permissions to this file on boot:**
   ```bash
   sudo nano /usr/lib/tmpfiles.d/daphne.conf
   ```
   Open a text editor to create a configuration file for `tmpfiles.d`. This file will define the permissions for the `/run/daphne/` directory.
   Add the Following Line in the Configuration File:
   ```bash
   d /run/daphne 0755 <user> <group>
   ```

   This line specifies the permissions for the `/run/daphne/` directory:

- `d`: Indicates a directory.
- `/run/daphne`: The path to the directory.
- `0755`: Specifies the permissions (read, write, and execute for the owner, and read and execute for others).
- `<user>`: Replace this with the actual user that should own the directory (e.g., `www-data`).
- `<group>`: Replace this with the actual group that should own the directory (e.g., `www-data`).

Make sure to replace `<user>` and `<group>` with the appropriate user and group values for your system. After making these changes, save the file and exit the text editor.

## 5. Configure Nginx to reverse proxy to Daphne ASGI server

Edit the Nginx configuration file, for example, `/etc/nginx/sites-available/Maintenance`:

```nginx
server {
    listen 0.0.0.0:80;
    server_name 192.168.1.254; #replace with your server domain

    location = /favicon.ico { access_log off; log_not_found off; }
    location /static/ {
        root /home/user/Maintenance-server;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/run/daphne/daphne.sock;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```
## 6. Update WebSocket Connection in JavaScript

Update the WebSocket connection in your `liveData.html`:

```javascript
const socket = new WebSocket('ws://192.168.1.254/chat/'); //replace with your server domain 
```
Note that the port is omitted in the WebSocket URL since you are using the default HTTP port (80).

## 7. Restart Nginx

To apply changes or reload the configuration in Nginx, you can use the following command:

```bash
sudo systemctl restart nginx
```


# Troubleshooting

## 1. Handling Daphne Error - AppRegistryNotReady

If you encounter an error similar to `django.core.exceptions.AppRegistryNotReady: Apps aren't loaded yet` when starting `daphne.sock`, follow the steps below:

1. **Add `django_asgi_app` Below Import Line:**

    ```python
    from django.core.asgi import get_asgi_application
    django_asgi_app = get_asgi_application()
    ```

    - This addition is necessary to handle the `AppRegistryNotReady` error. Placing it below the `get_asgi_application` import line ensures that the ASGI application is properly loaded.

2. Restart Daphne:

    After making this modification, restart the Daphne service:

    ```bash
    sudo systemctl restart daphne
    ```

    - Restarting Daphne allows the changes to take effect.


This modification helps resolve the `AppRegistryNotReady` error by ensuring that the ASGI application is loaded correctly. The warning box provides a visual cue for users to pay attention to these critical steps.

## 2. Fixing CSS styles not being displayed due to incorrect permissions

If you are facing issues with CSS files not being displayed, follow the steps below to give the necessary permissions:

1. **Provide Home Directory Permissions:**

    ```bash
    chmod 755 /home/user
    ```

    - This command sets the permissions for the home directory (`/home/user`). The `755` permission grants read, write, and execute permissions for the owner, and read and execute permissions for others.

    - Adjust the path (`/home/user`) to match the actual home directory path.

2. **Restart Nginx:**

    After updating the permissions, it's a good practice to restart Nginx:

    ```bash
    sudo systemctl restart nginx
    ```

    - Restarting Nginx ensures that the changes take effect.

This command resolves issues related to CSS files not being displayed by granting the necessary permissions to the home directory. After executing these steps, check if the CSS files are now loading correctly on your website.


