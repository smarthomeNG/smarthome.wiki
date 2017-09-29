**ACHTUNG: Diese Seite ist noch work in progress - es fehlen noch eine ganze Menge Schritte!**

# Annahmen
Diese Anleitung hat folgende Annahmen
* NGINX wird auf einem frisch aufgesetzten RaspberryPi mit "Raspbian Stretch Lite" installiert.
* Der RaspberryPi dient ausschliesslich der Funktion als ReverseProxy
* Der Standarduser heißt weiterhin "pi"
* Eine DynDNS (o.ä.) Domain ist vorhanden und leitet auf die aktuelle Internet IP
* SmartHomeNG und SmartVISU sind auf einem separaten Rechner im gleichen LAN installiert.

# Basiskonfiguration
* Deutsches Keyboard festlegen: /etc/default/keyboard editieren und in der Zeile `XKBLAYOUT="..."` ein "de" eintragen. Danach `sudo reboot now` eingeben, um neu zu starten.
* Aus Sicherheitsgründen das Standard-Passwort für "pi" ändern: Als User "pi" mit Standard-Passwort einloggen und mit `passwd` ein neues Passwort setzen.

# SSH Zugang auf non default Port legen: 
```
sudo nano /etc/ssh/sshd_config
```
Dort in der Zeile mit "Port" den Kommentar "#" entfernen und bspw. "Port 666" eintragen -> danach geht die SSH Verbindung noch noch über Port 666!
```
sudo /etc/init.d/ssh restart
```
**Falls der RaspberryPI im Weiteren per SSH konfiguriert werden soll:** Via ```sudo raspi-config``` und ```Interfacing Options``` noch den remote SSH Zugang aktivieren (sollte im Dauerbetrieb dann wieder deaktiviert werden!)

# NGINX installieren:
```
sudo apt-get update
sudo apt-get install nginx-full
```

# GeoIP installieren:
```
sudo apt-get install geoip-database libgeoip1
cd /usr/share/GeoIP/
sudo wget http://geolite.maxmind.com/download/geoip/database/GeoLiteCountry/GeoIP.dat.gz
sudo gunzip GeoIP.dat.gz
```

# Let's Encrypt Server-Zertifikate 
(nach https://goneuland.de/debian-9-stretch-lets-encrypt-zertifikate-mit-certbot-erstellen/)

Certbot installieren:
```
sudo apt-get install certbot
```
Nun die Datei /etc/nginx/snippets/letsencrypt.conf bearbeiten:
```
sudo nano /etc/nginx/snippets/letsencrypt.conf
```
Dort folgenden Inhalt einfügen, damit certbot die Identität überprüfen kann.:
```
location ^~ /.well-known/acme-challenge/ {
 default_type "text/plain";
 root /var/www/letsencrypt;
}
```

```
sudo mkdir -p /var/www/letsencrypt/.well-known/acme-challenge
```
```
sudo nano /etc/nginx/sites-available/default
```
Dort unterhalb von `listen [::]:80 default_server;` die Zeile `include /etc/nginx/snippets/letsencrypt.conf;` einhängen:
```
server {
        listen 80 default_server;
        listen [::]:80 default_server;
        include /etc/nginx/snippets/letsencrypt.conf;
[...]
```
```
sudo service nginx restart
```
Temporär Port 80 im Router auf den RaspberryPi weiterleiten !
```
sudo certbot certonly --rsa-key-size 4096 --webroot -w /var/www/letsencrypt -d <mydomain>.<myds>.<me> 
```

Nachdem man seine E-Mail eingegeben hat, sollte die Generierung erfolgreich durch laufen und mit
```
Generating key (4096 bits): /etc/letsencrypt/keys/0000_key-certbot.pem
Creating CSR: /etc/letsencrypt/csr/0000_csr-certbot.pem
```
enden.

Port 80 im Browser wieder schließen, dafür Port 443 (https) entsprechend auf den ReverseProxy weiterleiten!

# NGINX Konfiguration
/etc/nginx/nginx.conf bearbeiten und direkt im "http" Block die GeoIP Einstellungen hinzufügen. Unter der Konfiguration der "virtual hosts" noch einen Block als Schutz gegen Denial of Service Angriffe ergänzen:
```
http {
    ##
    # GeoIP Settings
    # Nur Länder aus erlaubten IP Bereichen dürfen den ReverseProxy
    # passieren!
    # https://www.howtoforge.de/anleitung/nginx-besucher-mit-dem-geoip-modul-nach-landern-blocken-debianubuntu/
    ##
    geoip_country /usr/share/GeoIP/GeoIP.dat;
    map $geoip_country_code $allowed_country {
        default yes;
        BY no;
        BR no;
        KP no;
        KR no;
        RS no;
        RO no;
        RU no;
        CN no;
        CD no;
        NE no;
        GH no;
        IQ no;
        IR no;
        SY no;
        UA no;
    }
[...]
    ##
    # Virtual Host Configs
    ##

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;

    ##
    # Harden nginx against DDOS
    ##

    client_header_timeout 10;
    client_body_timeout   10;
}
```
NGINX mit `sudo service nginx restart` neu starten.

## /etc/nginx/conf.d/\<mydomain\>.\<myds\>.\<me\>.conf erstellen
```
server {
    server_tokens off;
    
    ## Blocken, wenn Zugriff aus einem nicht erlaubten Land erfolgt ##
    if ($allowed_country = no) {
        return 403;
    }    
    
    # https://www.cyberciti.biz/tips/linux-unix-bsd-nginx-webserver-security.html
    ## Block download agents ##
    if ($http_user_agent ~* LWP::Simple|BBBike|wget) {
        return 403;
    }

    ## Block some robots ##
    if ($http_user_agent ~* msnbot|scrapbot) {
        return 403;
    }

    ## Deny certain Referers ##
    if ( $http_referer ~* (babes|forsale|girl|jewelry|love|nudit|organic|poker|porn|sex|teen) )
    {
        return 403;
    }

    listen 443 ssl default_server;
    server_name <mydomain>.<myds>.<me>;

    ##
    # SSL
    ##
    
    ## Activate SSL, setze SERVER Zertifikat Informationen ## 
    # Generiert via Let's Encrypt! 
    ssl on;
    ssl_certificate /etc/letsencrypt/live/<mydomain>.<myds>.<me>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<mydomain>.<myds>.<me>/privkey.pem;
    ssl_session_cache builtin:1000 shared:SSL:10m;
    # unsichere SSL Ciphers deaktivieren!
    ssl_ciphers    HIGH:!aNULL:!eNULL:!LOW:!3DES:!MD5:!RC4;
    
    ##
    # HSTS
    ##

    add_header Strict-Transport-Security "max-age 31536000; includeSubDomains";

    ##
    # global
    ##

    root /var/www/<mydomain>.<myds>.<me>;
    index index.php index.htm index.html;
    
    # Websocket Weiterleitung zu SmartHomeNG mit Basic Auth
    location / {
        auth_basic "Restricted Area: smartVISU";
        auth_basic_user_file /etc/nginx/.htpasswd;

        if ($allowed_country = no) {
                return 403;
        }
        if ($http_upgrade = websocket) {
                proxy_pass http://<SmartHomeNG LAN IP>:<Websocket Port>;
        }
        if ($http_upgrade != websocket) {
                return 403;
        }
    }

    # Zugriff auf die SmartVISU mit Basic Auth
    location /smartVISU {      
        auth_basic "Restricted Area: smartVISU";
        auth_basic_user_file /etc/nginx/.htpasswd;

        # Zugreifendes Land erlaubt? 
        if ($allowed_country = no)  {
                return 403;
        }
        proxy_pass http://<SmartVISU Server LAN IP>/smartVISU;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    # Alexa Plugin Weiterleitung
    location /alexa {
        auth_basic "Restricted Area: Alexa";
        auth_basic_user_file /etc/nginx/.htpasswd;
        if ($allowed_country = no) {
                return 403;
        }
        proxy_pass http://<SmartHomeNG LAN IP>:<Alexa Plugin Port>/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Network Plugin Weiterleitung
    location /shng {
        auth_basic "Restricted Area: SmartHomeNG";
        auth_basic_user_file /etc/nginx/.htpasswd;

        if ($allowed_country = no) {
                return 403;
                break;
        }
        proxy_pass http://<SmartHomeNG LAN IP>:<Network Plugin Port>/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## NGINX reloaden:
```
/etc/init.d/nginx reload
```

## .htaccess File erstellen
```
sudo apt-get install apache2-utils

sudo htpasswd -c /etc/nginx/.htpasswd <username>
```
Dann ein Passwort vergeben.

Der Zugriff auf https://<mydomain>.<myds>.<me>/smartVISU sollte nun klappen.

## Nacharbeiten: Port 80 in NGINX deaktivieren
Da NGINX im LAN aktuell auf Port 80 noch konfiguriert ist, sollte man in der /etc/nginx/sites-available/default noch ein `return 403` ergänzen und NGINX neu starten: 
```
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        return 403;

        include /etc/nginx/snippets/letsencrypt.conf;
```
```
/etc/init.d/nginx reload
```

## Firewall konfigurieren
/etc/iptables.firewall.rules

```
*filter

#  Allow all loopback (lo0) traffic and drop all traffic to 127/8 that doesn't use lo0
-A INPUT -i lo -j ACCEPT
-A INPUT -d 127.0.0.0/8 -j REJECT

# komisch aussehende Pakete
-A INPUT -p tcp ! --syn -m state --state NEW -j DROP
-A INPUT -f -j DROP
-A INPUT -p tcp --tcp-flags ALL ALL -j DROP
-A INPUT -p tcp --tcp-flags ALL NONE -j DROP

#  Accept all established inbound connections
-A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

#  Allow all outbound traffic - you can modify this to only allow certain traffic
-A OUTPUT -j ACCEPT

#  Allow HTTP and HTTPS connections from anywhere (the normal ports for websites and SSL).
#-A INPUT -p tcp --dport 80 -j ACCEPT
-A INPUT -p tcp --dport 443 -j ACCEPT

#  Allow SSH connections
#  The -dport number should be the same port number you set in sshd_config
#-A INPUT -p tcp -m state --state NEW -m tcp --dport 22 -j ACCEPT

#  Allow all from Hauptrechner
-A INPUT -s 192.168.178.25/24 -j ACCEPT	

#  Allow ping
-A INPUT -p icmp --icmp-type echo-request -j ACCEPT

#  Log iptables denied calls
-A INPUT -m limit --limit 5/min -j LOG --log-prefix "iptables denied: " --log-level 7

#  Drop all other inbound - default deny unless explicitly allowed policy
-A INPUT -j DROP
#-A FORWARD -j DROP

COMMIT
```
