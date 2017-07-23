# Umstellung auf das Database Plugin

## Installation von MariaDB 
Eine sinnvolle Alternative zu SQlite ist Maria DB. Mit dem Database Plugin sind jedoch auch andere Datenbanken mit Kompatibilität zur Python DB API 2 möglich.

```
sudo apt-get update
sudo apt-get install mariadb-server
```
Die Installationsroutine fordert dabei zur Eingabe eines Passworts für den User "root" auf. Hier ist darauf zu achten, ein möglichst sicheres Passwort zu wählen.

