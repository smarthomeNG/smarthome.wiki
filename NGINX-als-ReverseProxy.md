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
Dort unterhalb von `listen [::]:80 default_server;` die Zeile `include /etc/nginx/snippets/letsencrypt.conf;` einhängen.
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

# NGINX Konfiguration
## /etc/nginx/nginx.conf bearbeiten:
```
user www-data;
worker_processes 4;
pid /run/nginx.pid;

events {
    worker_connections 768;
    # multi_accept on;
}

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

    ##
    # Basic Settings
    ##

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    types_hash_max_size 2048;
    server_names_hash_bucket_size 64;

    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    ##
    # SSL Settings
    ##
        
    # SSLv3 wird hier explizit nicht gelistet (POODLE!)
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_prefer_server_ciphers on;

    ##
    # Logging Settings
    # access.log: Protokollierung der Zugriffe
    # error.log: Protokollierung der Fehler
    # Beide wichtige Quelle für Fehlersuche!!!
    ##

    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;

    ##
    # Gzip Settings
    ##

    gzip on;
    gzip_disable "msie6";
    gzip_min_length   1100;
    gzip_vary         on;
    gzip_proxied      any;
    gzip_buffers      16 8k;
    gzip_comp_level   6;
    gzip_http_version 1.1;
    gzip_types        text/plain text/css application/json application/x-javascript text/xml application/xml
                      application/rss+xml text/javascript images/svg+xml application/x-font-ttf font/opentype
                      application/vnd.ms-fontobject;

    ##
    # Virtual Host Configs
    ##

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;

    ##
    # NGINX gegen Denial Of Service Attacken absichern
    ##

    client_header_timeout 10;
    client_body_timeout   10;
    keepalive_timeout     10 10;
    send_timeout          10;
}
```

## /etc/nginx/conf.d/\<mydomain\>.\<myds\>.\<me\>.conf erstellen
```
server {
    server_tokens off;
    listen 80 default_server;
    server_name <mydomain>.<myds>.<me>;
    root /var/www/html;
    index index.php index.htm index.html;
    # Anfragen auf Port 80 mit Code 403 abweisen
    # Der "return 403" muss temporär für die Let's Encrypt Zertifikatserstellung 
    # auskommentiert werden!
    return 403;
}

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
    
    ## Client-Zertifikate ##
    # Informationen zur Erstellung der Zertifikate, siehe: 
    # https://arcweb.co/securing-websites-nginx-and-client-side-certificate-authentication-linux/
    ssl_client_certificate /etc/ssl/ca/certs/ca.crt;
    ssl_crl /etc/ssl/ca/private/ca.crl;
    ssl_verify_client optional;
    ssl_session_timeout 5m;

    ##
    # HSTS
    ##

    add_header Strict-Transport-Security "max-age 31536000; includeSubDomains";

    ##
    # global
    ##

    root /var/www/<mydomain>.<myds>.<me>;
    index index.php index.htm index.html;

    # diese Location wird nur für die Websocket-Verbindung zu 
    # SmartHomeNG benötigt
    location / {  
        #Prüfung, ob Clientzertifikat gültig ist
        if ($ssl_client_verify != SUCCESS) {
            return 403;
        }

        # Prüfung, ob eine Websocket-Verbindung vorliegt
        # Wenn ja, dann Weiterleitung auf die SmartHomeNG-IP auf dem Websocket-Port
        # Wenn nein, dann 403er zurückgeben
        if ($http_upgrade = websocket) {
            proxy_pass http://<SmartHomeNG LAN IP>:2424;
        }
        if ($http_upgrade != websocket) {
             return 403;
        }
    }

    # Spezielle privacy.htm Seite für Amazon Web Services (Alexa) 
    # öffentlich zugänglich.
    # Die Datei muss unter /var/www/<mydomain>.<myds>.<me> liegen!
    location = /privacy.htm { }    

    # Zugriff auf die SmartVISU
    location /smartVISU {
        # Clientzertifikat gültig?
        if ($ssl_client_verify != SUCCESS) {
            return 403;
            break;
        }
        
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

    # Weiterleitung für Alexa Plugin von SmartHomeNG
    # Hier keine Clientzertifikate, dafür Basic Auth
    location /alexa {
        auth_basic "Restricted Area: Alexa";
        # htpasswd-File für Alexa Zugriff:
        auth_basic_user_file /etc/nginx/.alexa;
        
        # Zugreifendes Land erlaubt?  
        if ($allowed_country = no) {
            return 403;
        }
        
        proxy_pass http://<SmartHomeNG LAN IP>:<Port Alexa Plugin>/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }   
    
    # SmartHomeNG Network Plugin für EgiGeoZone
    # Absicherung auch nur via Basic Auth
    location /shng {
        auth_basic "Restricted Area: SmartHomeNG";
        # htpasswd-File für Network Plugin
        auth_basic_user_file /etc/nginx/.shng;

        # Zugreifendes Land erlaubt?      
        if ($allowed_country = no) {
            return 403;
        }
        proxy_pass http://<SmartHomeNG LAN IP>:<Port Network Plugin>/;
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
