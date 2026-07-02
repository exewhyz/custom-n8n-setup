# n8n EC2 Docker Setup

Production-ready n8n setup using:
- Docker Compose
- Nginx reverse proxy
- HTTPS support
- Telegram webhook support

## Requirements

- Ubuntu EC2
- Docker
- Docker Compose
- Domain pointing to EC2

Example:
custom-n8n.grettech.com

## Start n8n

docker compose up -d

## Install Nginx

sudo apt update
sudo apt install nginx -y

## Copy nginx config

sudo cp nginx.conf /etc/nginx/sites-available/n8n

## Enable site

sudo ln -s /etc/nginx/sites-available/n8n /etc/nginx/sites-enabled/

## Test nginx

sudo nginx -t

## Restart nginx

sudo systemctl restart nginx

## Install SSL

sudo apt install certbot python3-certbot-nginx -y

sudo certbot --nginx -d custom-n8n.grettech.com

## Access n8n

https://custom-n8n.grettech.com

## Telegram Webhook

Use:
https://custom-n8n.grettech.com/webhook/telegram
