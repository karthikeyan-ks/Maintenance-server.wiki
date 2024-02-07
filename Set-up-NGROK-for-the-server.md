# Set up NGROK for the server

### 1. Sign Up on Ngrok.com

Visit [Ngrok](https://ngrok.com/) and sign up for an account.

### 2. Install Ngrok

Run the following commands to install Ngrok on your system:

```bash
curl -s https://ngrok-agent.s3.amazonaws.com/ngrok.asc | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null && echo "deb https://ngrok-agent.s3.amazonaws.com buster main" | sudo tee /etc/apt/sources.list.d/ngrok.list && sudo apt update && sudo apt install ngrok
```

### 3. Add Auth Token

Execute the following command in your terminal to add your Ngrok authentication token:

```bash
ngrok authtoken <your-authentication-token>
``` 
Replace <your-authentication-token> with the actual authentication token you obtained from Ngrok when signing up.

### 4. Update Nginx Configuration

Modify your Nginx configuration by replacing the server name with the static domain of Ngrok or use `_` as a wildcard. Open your Nginx configuration file, usually located at `/etc/nginx/nginx.conf` or in the `/etc/nginx/sites-available/` directory.

```nginx
server {
    listen 80;
    server_name your-ngrok-subdomain.ngrok-free.app; # Replace with your Ngrok subdomain

    location / {
        # Your other configuration settings
        # ...
    }
}
```
Make sure to replace `your-ngrok-subdomain` with your actual Ngrok subdomain. After making the changes, reload the Nginx service:

```bash
sudo service nginx reload
```

### 5. Define WebSocket in liveData.html

Add the following JavaScript code to your `liveData.html` file to define the WebSocket:

```javascript
const socket = new WebSocket('wss://your-ngrok-subdomain.ngrok-free.app/chat/');
```
Make sure to replace your-ngrok-subdomain with your actual Ngrok subdomain.

This WebSocket connection is now configured to use Ngrok for your project.

### 6. Test Ngrok

Run the following command to test Ngrok:

```bash
ngrok http --domain=your-ngrok-subdomain 80
```

### 7. Run Ngrok on Boot (Optional)

Create a systemd service file for Ngrok. For example, create a file named `/etc/systemd/system/ngrokrun.service` with the provided content. Replace placeholders with actual paths and user/group information.
```systemd
[Unit]
Description=ngrok HTTP Tunnel

[Service]
ExecStart=ngrok http --domain=bengal-nearby-daily.ngrok-free.app 80
Restart=always
User=your_username
Group=your_group
WorkingDirectory=/path/to/ngrok

[Install]
WantedBy=multi-user.target
```

Enable and start the service

```bash
sudo systemctl enable ngrokrun
sudo systemctl start ngrokrun
```
This ensures that Ngrok will start on boot, providing continuous tunneling services for your project.

## Troubleshooting: Forbidden (403) Error

#### If you encounter a CSRF verification failed error, follow these steps:

1. Update Django's `ALLOWED_HOSTS` in `settings.py`:

```python
ALLOWED_HOSTS = ['your-ngrok-subdomain.ngrok.io', 'localhost', '127.0.0.1']
```

#### Update Django's `CSRF_TRUSTED_ORIGINS` in your `settings.py`:

```python
CSRF_TRUSTED_ORIGINS = ['https://your-ngrok-subdomain.ngrok.io']
```
Make sure to replace your-ngrok-subdomain with your actual Ngrok subdomain.