Ein SSL Zertifikat kann über StartSSL https://www.startssl.com bezogen werden. Über diverse Tools auf der Seite kann man alle Schlüssel und Serverzertifikate erstellen. 
Die Seite ist gut dokumentiert. 

Zu beachten ist, dass man seinen privaten Schlüssel entschlüsselt, um nicht bei jedem Apache Neustart ein Passwort eingeben zu müssen. 
Übrigens, die anzugebene Subdomain ist www.meineDomain.de

Die Zertifikate müssen auf den/die Server gebracht werden. Dazu eignet sich scp. 
Wie man die Zertifikate auf die jeweiligen Webserver einbindet ist auf der StartSSL Seite dokumentiert (s. Installation)