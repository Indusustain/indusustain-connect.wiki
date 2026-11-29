Run both together: your Go binary managed as a systemd service on an internal port (127.0.0.1:8080) behind Nginx handling TLS (443) and HTTP redirect (80). They are not competing choices—systemd keeps your Go process alive across reboots and crashes, while Nginx handles encryption, clean <ip-address>/ URLs without port numbers, and HTTP security headers.

### How Commercial Loggers (Like SuryaLogix) Work vs. Your Go + Nginx Stack <br>
Industrial solar dataloggers (such as SuryaLogix) run an embedded Linux web server (typically Nginx, Lighttpd, or Apache) listening directly on standard ports 80 (HTTP) and 443 (HTTPS), managed by systemd on boot:<br>

* When an engineer enters <ip-address> in a browser, the web server's default index or redirect routes immediately to /login.php (in a PHP-FPM stack) or /login (in a Go stack).

* Behind the scenes, a separate background daemon (C/C++, Python, or Go) polls inverters over RS-485 Modbus RTU / Modbus TCP and writes telemetry to a local database, while the web frontend reads from it.

* With Go + Nginx, you improve on legacy PHP setups because your entire SCADA poller, API, and embedded HTML/JS/CSS (//go:embed) compile into one static binary with zero PHP interpreter overhead or file-upload attack surface.

```
Layer                              | Legacy PHP Datalogger Pattern                         | Your Recommended Production Architecture

Boot & Process Supervision         | systemd services for web server + poller daemon       | systemd service for Go binary + systemd for Nginx
Public Entry Point                 | <ip-address>/login.php on port 80 / 443               | https://<ip-address>/ (port 443, auto-redirected from 80)
Application Runtime                | Nginx/Lighttpd + PHP-FPM + separate poller            | Single compiled Go binary bound to 127.0.0.1:8080
TLS & Security Headers | Often plain HTTP on LAN or basic self-signed TLS                  | Nginx TLS termination + HSTS, X-Frame-Options, rate limiting

```
Production Setup: Go (systemd) + Nginx (TLS) on 192.168.1.82
1. Bind Your Go Binary Strictly to Localhost (127.0.0.1:8080)
In your Go server, listen on 127.0.0.1:8080 rather than 0.0.0.0:8080 so nobody on the network can bypass Nginx and hit your Go app unencrypted. Run it via /etc/systemd/system/indusustain-scada.service:
```
[Unit]
Description=InduSustain Solar SCADA Engine & API
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=indusustain
Group=indusustain
WorkingDirectory=/opt/indusustain
ExecStart=/opt/indusustain/scada-server
Restart=always
RestartSec=3
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/opt/indusustain/data

[Install]
WantedBy=multi-user.target
```
Verification: Run sudo systemctl enable --now indusustain-scada.service and confirm ss -tulpn | grep 8080 shows 127.0.0.1:8080 (not 0.0.0.0:8080).

2. Configure Nginx as Reverse Proxy on Ports 80 & 443
Install Nginx (sudo apt update && sudo apt install -y nginx), place your TLS cert/key in /etc/nginx/ssl/ (chmod 600 on key.pem), and configure /etc/nginx/sites-available/scada:
```
server {
    listen 80 default_server;
    server_name _;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl default_server;
    server_name _;

    ssl_certificate     /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    # OT Web Security Hardening Headers
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer" always;

    # Clean root URL (<ip-address>/) proxied to Go
    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```
Enable the site and reload Nginx:

```
sudo ln -sf /etc/nginx/sites-available/scada /etc/nginx/sites-enabled/scada
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl enable --now nginx && sudo systemctl reload nginx
```
Verification: Open [http://192.168.1.82](http://192.168.1.82) in your browser—it automatically redirects to [https://192.168.1.82/](https://192.168.1.82/) with no port number required, just like a commercial datalogger.

### Solar Plant OT Security Checklist (IEC 62443 / Field Baseline)
* Network Segmentation: Place the datalogger on a dedicated OT / SCADA VLAN, separate from corporate office Wi-Fi and guest networks. Never expose ports 80, 443, 22, or 502 (Modbus TCP) directly to the public internet; use an outbound WireGuard/OpenVPN tunnel or cellular router VPN for remote monitoring.

* Host Firewall (ufw): Permit only ports 22 (SSH), 80 (HTTP redirect), and 443 (HTTPS) from the control room / engineering workstation subnet.

* Authentication & Session Security: Replace admin / admin on first boot (force a password change on initial setup), hash passwords with bcrypt or argon2id in SQLite, use HttpOnly; Secure; SameSite=Strict session cookies, and rate-limit /login attempts in Nginx (limit_req_zone) to block brute-force scans.

* SD Card / eMMC Integrity: Enable SQLite WAL mode with periodic checkpoints and mount logs in RAM (tmpfs or log2ram) so continuous inverter polling does not wear out flash storage in the field.

Nginx is active and serving /home/indusustain with directory listing enabled (autoindex on), which is why it shows .bash_history, solar_scada.html, and InduSustain_Systems_logo2.png instead of opening solar_scada.html directly. Also, a self-signed certificate shows a security warning in the browser until trusted, and HTTP (80) should redirect to HTTPS (443) while hiding internal dot-files and directory listings.

1.Update Nginx to Redirect HTTP to HTTPS, Hide Dot-Files, and Serve solar_scada.html:On indusustain SSH.Replace /etc/nginx/sites-available/scada so port 80 redirects to https://, autoindex is off, hidden files (.bash_history, .ssh, .profile) are blocked, and / serves solar_scada.html (while proxying /api/ to your Go backend on 127.0.0.1:8080 when ready):
```
sudo tee /etc/nginx/sites-available/scada > /dev/null <<'EOF'
server {
    listen 80 default_server;
    server_name _;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl default_server;
    server_name _;

    ssl_certificate     /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer" always;

    root /home/indusustain;
    index solar_scada.html;
    autoindex off;

    location = / {
        try_files /solar_scada.html =404;
    }

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ /\.(?!well-known) {
        deny all;
        return 404;
    }
}
EOF
sudo ln -sf /etc/nginx/sites-available/scada /etc/nginx/sites-enabled/scada
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```
Verification: sudo nginx -t prints syntax is ok and test is successful, and opening [https://192.168.1.82/](https://192.168.1.82/) loads solar_scada.html with no directory listing.

2.Make Sure /etc/nginx/nginx.conf Includes sites-enabled:On indusustain SSH.If [https://192.168.1.82/](https://192.168.1.82/) still shows the old directory listing, check that /etc/nginx/nginx.conf has include /etc/nginx/sites-enabled/*; inside its http { ... } block and no conflicting default server block
```
grep -n "sites-enabled" /etc/nginx/nginx.conf
```
Verification: The output shows an active include /etc/nginx/sites-enabled/*; line inside http, and reloading Nginx applies the new config.

3.Install cert.pem in Your Browser/OS Trust Store to Stop Certificate Warnings:On your laptop.Copy /etc/nginx/ssl/cert.pem to your laptop (scp indusustain@192.168.1.82:/etc/nginx/ssl/cert.pem .), then import cert.pem into Trusted Root Certification Authorities (Windows certmgr.msc / mmc, macOS Keychain Access, or browser certificate settings).Verification: Reopening [https://192.168.1.82/](https://192.168.1.82/) in a fresh browser window connects directly over HTTPS without a self-signed certificate warning.

Quick Security Note for /home/indusustainOnce your Go binary (//go:embed) is ready, serve solar_scada.html and InduSustain_Systems_logo2.png directly from Go (127.0.0.1:8080) and point Nginx location / to proxy_pass [http://127.0.0.1:8080](http://127.0.0.1:8080); instead of pointing Nginx root at /home/indusustain. That keeps your user home directory and shell files completely outside the web server's document root.

Nginx is returning 404 Not Found because the request hit a server block whose root or location does not match /home/indusustain/solar_scada.html (or another server block in /etc/nginx/conf.d/ or /etc/nginx/sites-enabled/ is intercepting the request). The browser still shows "insecure" because the self-signed certificate in /etc/nginx/ssl/cert.pem is not yet trusted by the laptop's OS/browser.

1.Check Which Server Block Is Matching Port 443 and 80:On indusustain SSH.Run sudo nginx -T | grep -E "server_name|listen|root|index|try_files|include" to inspect the active merged configuration and spot any extra server block or conf.d file overriding /etc/nginx/sites-enabled/scada.Verification: The output shows your listen 80, listen 443 ssl, root /home/indusustain;, and index solar_scada.html; lines without a conflicting default block taking priority.

2.Verify File Permissions and Paths Under /home/indusustain:On indusustain SSH.Confirm solar_scada.html and InduSustain_Systems_logo2.png exist in /home/indusustain and are readable by the Nginx worker user (www-data).
```
ls -la /home/indusustain/solar_scada.html /home/indusustain/InduSustain_Systems_logo2.png
chmod o+rx /home/indusustain
chmod 644 /home/indusustain/solar_scada.html /home/indusustain/InduSustain_Systems_logo2.png
```
Verification: ls -la lists both files with -rw-r--r-- (644) permissions and non-zero byte sizes

3.Simplify the Location Block and Reload Nginx:On indusustain SSH.If try_files /solar_scada.html =404; inside location = / caused a 404 due to internal rewrite behavior, update /etc/nginx/sites-available/scada so index solar_scada.html; handles / cleanly:
```
sudo tee /etc/nginx/sites-available/scada > /dev/null <<'EOF'
server {
    listen 80 default_server;
    server_name _;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl default_server;
    server_name _;

    ssl_certificate     /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer" always;

    root /home/indusustain;
    index solar_scada.html;
    autoindex off;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ /\.(?!well-known) {
        deny all;
        return 404;
    }
}
EOF
sudo nginx -t && sudo systemctl reload nginx
```
Verification: sudo nginx -t prints test is successful, and curl -skI [https://192.168.1.82/](https://192.168.1.82/) returns HTTP/1.1 200 OK.

4.Trust cert.pem to Clear the Insecure Warning:On your laptop.Copy /etc/nginx/ssl/cert.pem from 192.168.1.82 to your laptop and import it into Trusted Root Certification Authorities in your OS/browser trust store, then reopen [https://192.168.1.82/](https://192.168.1.82/).

Verification: The browser opens the SCADA login page directly over HTTPS without a certificate warning.

[https://192.168.1.82/](https://192.168.1.82/) is now serving solar_scada.html (HTTP/1.1 200 OK, 79570 bytes, text/html) with your security headers (X-Frame-Options: DENY, X-Content-Type-Options: nosniff, Referrer-Policy: no-referrer) active.

The server side is working—any remaining browser warning is purely because the self-signed certificate is not yet trusted on your laptop (192.168.1.72), or you typed http:// instead of https://.

1.Open the HTTPS URL Explicitly:Laptop browser.Enter [https://192.168.1.82/](https://192.168.1.82/) (with https://) in your browser address bar rather than plain 192.168.1.82.Verification: The browser attempts an encrypted TLS connection to 192.168.1.82 and loads the login screen.

2.Trust cert.pem to Remove the Insecure Warning:Laptop terminal + OS/Browser.Copy /etc/nginx/ssl/cert.pem from the board to your laptop (scp indusustain@192.168.1.82:/etc/nginx/ssl/cert.pem .) and import it into Trusted Root Certification Authorities in your OS or browser certificate manager.Verification: Reopening [https://192.168.1.82/](https://192.168.1.82/) in a fresh browser window shows the page without a self-signed certificate warning.

3.Confirm Image Asset Serving (InduSustain_Systems_logo2.png):On indusustain SSH.Check that InduSustain_Systems_logo2.png also returns 200 OK over HTTPS so your login screen emblem loads cleanly.
```
curl -skI https://192.168.1.82/InduSustain_Systems_logo2.png
```
Verification: The response header shows HTTP/1.1 200 OK and Content-Type: image/png.
