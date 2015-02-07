Das Portal ist in php v5.4 mit dem **Zend Framework 2** geschrieben. Für die automatische Anpassung an die verschiedenen Bildschirmformate u.a. der mobilen Endgeräte dient **Twitter Bootstrap**. Diese kleine CSS Bibliothek wurde nativ mit dem ZF2 ausgeliefert und musste nur wenig angepasst werden. 
Bei der Entwicklung wurde darauf geachtet, dass Widgets immer zum kleinsten Format 320x480 passen.

Als Datenbank kommt **MySQL** zum Einsatz, da die Daten hauptsächlich in relationaler Beziehung zueinander stehen. Sollte der Social Network Aspekt im Laufe der Zeit an Bedeutung gewinnen, ist eine zusätzliche Graphdatenbank geplant.
Als ORM wird **Doctrine2** genutzt. Z.Zt. werden zwei Datenbanken parallel betrieben, ein für Nakade selbst, die zweite für den **Wordpress Blog**.  

Für JavaScript wird das **jQuery** Framework eingesetzt. Die Wahl fiel auf dieses Framework wegen der vielen zur Verfügung stehenden Tools und Codeschnipsel. Bislang wurde **HighCharts** für die Darstellung von statistischen Grafiken eingesetzt. Zusätzlich wurde ein Codeschnipsel angepasst, der die Zeit bis zur nächsten Partie anzeigt.

Ab der Version 0.4 kommen die Template Engine **Twig**, sowie das CSS Tool **SASS** zum Einsatz. Es hat sich im Laufe der Entwicklung gezeigt, dass die native Template Engine von ZF2 nur die Basisbedürfnisse befriedigt. Durch den wiederkehrenden Einsatz von Widgets lohnt sich der Einsatz von zentralen Templates. Das lässt sich mit Twig besser lösen. Auch der Einsatz SASS ist ähnlich begründet.      

Für die Versionskontrolle wird **GIT** eingesetzt. Es gibt zwei öffentliche Repositories, bei **GitHub** unter der Organisation _Nakade-PlayInside_ und das Produktionsrepository bei **BitBucket**. Für ein Commit muss ein öffentlicher Schlüssel hinterlegt werden. Commitet wird nur auf dem Produktionsrepository, das GitHUb Repo ist die öffentliche MasterKopie. 
Bislang wird das Portal in einem 2-Stage Zyklus entwickelt, aber die Grundlage für einen 3-stage Zyklus wurde von Beginn an gelegt. Daher wird der Server z.Zt. aus dem Branch _test_ gezogen. Auf jedem Repo ist zudem der Public Key des CI Servers hinterlegt. 

Das Deployment wird mit Hilfe des CI Servers **Jenkins** erledigt. Das BuildScript _build.xml_ wird mit dem Quelcode ausgeliefert. 