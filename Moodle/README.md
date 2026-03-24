# Moodle Production Docker Setup

This project provides a production-oriented Docker setup for **Moodle** using:

- **Nginx** as reverse proxy
- **Moodle** running behind Nginx
- **MariaDB 10.11**
- **Redis**
- a separate **cron** container
- persistent Docker volumes for database and Moodle data

## Project structure

```text
Moodle/
├─ nginx/
│  ├─ certs/
│  └─ conf.d/
│     └─ moodle.conf
├─ docker-compose.yml
├─ Dockerfile
└─ README.md
Test mode without certificates

If you want to test the stack before adding SSL certificates, use an HTTP-only Nginx configuration.

Start the stack

Run:

docker compose down -v
docker compose build --no-cache
docker compose up -d

Then open:

http://localhost/install.php
Moodle installation settings

Use these values during the Moodle setup:

Database type: MariaDB
Host server: mariadb
Database name: moodle
Database user: moodle
Database password: change_this_db_password
Data directory: /srv/moodledata
Switching to HTTPS later

Once you have valid SSL certificates, place them in:

nginx/certs/fullchain.pem
nginx/certs/privkey.pem

Then replace the HTTP-only Nginx config with an HTTPS-enabled configuration and expose port 443.

Typical HTTPS setup includes:

redirecting HTTP to HTTPS
loading the certificate and private key from nginx/certs
forwarding requests from Nginx to the Moodle container

After enabling HTTPS, restart the stack:

docker compose down
docker compose up -d --build
Important Moodle config behind Nginx

When running Moodle behind Nginx as a reverse proxy, update config.php after installation and add:

$CFG->reverseproxy = true;
$CFG->sslproxy = true;

For HTTP-only test mode, do not enable sslproxy until HTTPS is actually configured.

Useful commands

Start:

docker compose up -d

Stop:

docker compose down

Rebuild:

docker compose build --no-cache

View logs:

docker compose logs

Follow logs live:

docker compose logs -f
Notes
This setup is intended as a production baseline
For final production use, replace all placeholder passwords
Add real domain names and valid SSL certificates
Configure backups and monitoring before go-live