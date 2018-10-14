# Django

Restart Django App: `sudo systemctl restart gunicorn`

# Node

Restart `pm2 restart app`

# NGinx

Config: `/etc/nginx/sites-available`
Restart: `sudo systemctl restart` 

# Nginx, Node, and PM2

- PM2 is a process manager. It manages your applications states, so you can start, stop, restart and delete processes.
- PM2 can start on port 3001, Nginx can redirect traffic from travisbumgarner.photography to port 3001