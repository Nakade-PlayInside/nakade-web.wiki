Das Upgrade von php und Apache muss sorgfältig durchgeführt werden. Ein Bug beim Apache 2.4 führt sonst zu Komplikationen (Quelle: http://www.ivankrizsan.se/2014/07/17/upgrading-apache-http-server-2-2-to-2-4-on-ubuntu-12-04/ und besser http://dnaber.de/blog/2015/ubuntu-12-04-lts-update-auf-apache-2-4-und-php-5-5/).
**ACHTUNG!** Pfade, Sites und Log-Dateien können sich zwischen VM und Server etwas unterscheiden 

## Vorbereitung
Die Inhalte von mods-enabled und sites-enabled sichern:

    `ls -la /etc/apache2/mods-enabled > ~/mods-enabled.txt`
    `ls -la /etc/apache2/sites-enabled > ~/sites-enabled.txt`

sowie die Dateien von sites-available sichern:

    `mkdir ~/sites-available`
    `sudo cp -r /etc/apache2/sites-available/* ~/sites-available`

Bei Bedarf auch die die Logrotate Konfiguration für die Log-Dateien sichern. Wenn man bei der Installation aufpasst, kann dieser Schritt übergangen werden.

## Entfernen von Apache 2.2
Gucken, welche Pakete installiert sind:

    `dpkg --get-selections | grep apache`

Diese dann entfernen. Wichtig ist das apache2.2-common erst am Schluss entfernt wird:

      apt-get remove apache2
      apt-get remove apache2*
      apt-get purge apache2 apache2-utils apache2.2-bin apache2-common
      apt-get autoremove
     `dpkg -P apache2`
     `dpkg -P apache2-bin`
     `dpkg -P apache2-data`
     `dpkg -P apache2-utils`
     `dpkg -P libapache2-mod-php5`
     `dpkg -P apache2.2-common`

zuletzt ggf noch das Verzeichnis /etc/apache2 löschen

     `sudo rm -r /etc/apache2`

## Installation der neuen Pakete
PPA registrieren und Apache2 installieren:

    `add-apt-repository ppa:ondrej/php5`
    `apt-get update`
    `apt-get install apache2`

WICHTIG! Bei der Installation ggf. *.ini überschreiben, aber auf jeden Fall das Log Verzeichnis beibehalten (falls nicht, müssen die indiv. log-Dateien neu angelegt werden) 

In /etc/apache2/conf-available die Datei servername.conf anlegen...

    `sudo nano /etc/apache2/conf-available/servername.conf`
    
und editieren:

    `ServerName "localhost"`

und die Konfiguration aktivieren:

    `a2enconf servername`

## Mods reaktivieren
Über die abgesicherte ~/mods-enabled.txt überprüfen, welche Mods noch aktiviert werden müssen. Dazu sind zwei Terminals sinnvoll.

    `sudo a2enmod rewrite`
    `sudo a2enmod ssl`
    `sudo a2enmod cgi`

## Sites-available zurückschreiben
Die gesicherten Konfigurationsdateien zurückkopieren. Dabei gleich die Erweiterung **.conf** anhängen:

    `sudo mv ~/sites-available/nakade /etc/apache/sites-available/nakade.conf `
    `sudo mv ~/sites-available/nakade-common /etc/apache/sites-available/nakade-common.conf`

**Nicht Vergessen!** Die Inkludier-Befehle in nakade.conf anpassen.

## Sites aktivieren

   `sudo a2ensite nakade.conf`
   `sudo server apache2 reload`

Die Log-Datei auf Fehler überprüfen:

   `tail -n10 /var/log/apache2/nakade-error.log` 

## php 5.5 Installation
Bei der Installation die aktuelle xdebug.ini übernehmen.

    `sudo apt-get install php5`
    `sudo server apache2 restart`

## Überprüfen
Die neuen Versionen vom Apache und php überprüfen:
 
    `php -v`
    `apache2 -v`

Aktivierte Module:

    `php -m`

php-cli der Consolen-Befehle testen:

    `php /var/www/nakade/public/index.php autoConfirm`

Und zu guter Letzt die Seite aufrufen...

