Über die GeoIP Datenbank kann der Aufenthaltsort des eingeloggten Benutzers anhand der IP lokalisiert werden. Das ist von Vorteil für die automatische Bestimmung der Zeitzone. Über die Zeitzone können Termine entsprechend angepasst angzeigt werden.

Die GeoIp Datenbank, sowie deren Abhängigkeiten, werden über den Composer integriert. Ein Modul macht die Verwendung der DB über einen Service in dem ZF2 möglich.

**ACHTUNG!**
Es gibt einen Konflikt mit der GeoIP PECL Erweiterung. Um diesen zu beheben, muss das entsprechende Packet, sofern vorhanden, entfernt werden.

`sudo apt-get remove php5-geoip`