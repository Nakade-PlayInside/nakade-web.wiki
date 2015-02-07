## Zend Framework 2
Das Portal ist in php v5.4 mit dem **Zend Framework 2** geschrieben. Für die automatische Anpassung an die verschiedenen Bildschirmformate u.a. der mobilen Endgeräte dient **Twitter Bootstrap**. Diese kleine CSS Bibliothek wurde nativ mit dem ZF2 ausgeliefert und musste nur wenig angepasst werden. 
Bei der Entwicklung wurde darauf geachtet, dass Widgets immer zum kleinsten Format 320x480 passen.
Auf dem Server wird Linux Debian (Ubuntu LTS 12.04) eingesetzt.

## Datenbank
Als Datenbank kommt **MySQL** zum Einsatz, da die Daten hauptsächlich in relationaler Beziehung zueinander stehen. Sollte der Social Network Aspekt im Laufe der Zeit an Bedeutung gewinnen, ist eine zusätzliche Graphdatenbank geplant.
Als ORM wird **Doctrine2** genutzt. Z.Zt. werden zwei Datenbanken parallel betrieben, ein für Nakade selbst, die zweite für den **Wordpress Blog**.  

## JavaScript
Für JavaScript wird das **jQuery** Framework eingesetzt. Die Wahl fiel auf dieses Framework wegen der vielen zur Verfügung stehenden Tools und Codeschnipsel. Bislang wurde **HighCharts** für die Darstellung von statistischen Grafiken eingesetzt. Zusätzlich wurde ein Codeschnipsel angepasst, der die Zeit bis zur nächsten Partie anzeigt.

## Template Engine
Ab der Version 0.4 kommen die Template Engine **Twig**, sowie das CSS Tool **SASS** zum Einsatz. Es hat sich im Laufe der Entwicklung gezeigt, dass die native Template Engine von ZF2 nur die Basisbedürfnisse befriedigt. Durch den wiederkehrenden Einsatz von Widgets lohnt sich der Einsatz von zentralen Templates. Das lässt sich mit Twig besser lösen. Auch der Einsatz SASS ist ähnlich begründet.      

## VCS
Für die Versionskontrolle wird **GIT** eingesetzt. Es gibt zwei öffentliche Repositories, bei **GitHub** unter der Organisation _Nakade-PlayInside_ und das Produktionsrepository bei **BitBucket**. Für ein Commit muss ein öffentlicher Schlüssel hinterlegt werden. Commitet wird nur auf dem Produktionsrepository, das GitHUb Repo ist die öffentliche MasterKopie. 
Bislang wird das Portal in einem 2-Stage Zyklus entwickelt, aber die Grundlage für einen 3-stage Zyklus wurde von Beginn an gelegt. Daher wird der Server z.Zt. aus dem Branch _test_ gezogen. Auf jedem Repo ist zudem der Public Key des CI Servers hinterlegt. 

## Continuous Integration
Das Deployment wird mit Hilfe des CI Servers **Jenkins** erledigt. Das BuildScript _build.xml_ wird mit dem Quellcode ausgeliefert. Der Coding Style wird mit der _ruleset.xml_ überprüft, die ebenso mit dem Quellcode ausgeliefert wird. Jenkins zieht aus dem Repository den Quellcode und prüft alles auf syntaktische Richtigkeit, sowie Code Qualität. Dazu werden _MessDetektor_ (MD) für die Komplexität, _CopyAndPaste Detektor_ (cpd) für Codeverdoppelung, _DeadCode Detektor_ (dcd) für ungenutzen Code, sowie _phpUnit_ für automatische Tests durchlaufen. Über den _Composer_ werden zusätzliche Bibliotheken gezogen und in das Vendor Verzeichnis kopiert. Welche Bibliotheken aus welchen Quellen gezogen werden steht in der _composer.json_, die auch mit dem Quellcode ausgeliefert wird. Auf diese Weise werden die externen Quellen immer aktuell gehalten.
Schließlich wird der Quellcode gepackt und ins passende Verzeichnis des Webservers geschoben. Für die Aktivierung der aktuellen Version wird ein **symbolischer Link** gesetzt. 
Dabei wird der Quellcode auch versioniert. Die **Version** wird teilweise hardcodiert über die build.xml realisiert. Dort werden _Major_ und _Minor_ manuell festgelegt. Die _Buildnummer_ der CI wird automatisch eingefügt. Über das Shell-Script **version_dump.sh** wird die Versionsnummer in der **project.properties** angepasst. Aus dieser Datei bezieht das Portal seine Versionnummer im Footer. Script und Datei liegen auch im Quellcode.

## Composer
Der Composer ermöglicht externen Code aktuell in das Projekt einzubinden. Die Module werden in das Vendorverzeichnis aufgenommen. In der _composer.json_ stehen Quellen und Version des zusätzlichen Codes.
Die _composer.lock_ enthalt den aktuellen Code mit Verweisen auch auf den Cache. Diese beiden Dateien werden mit dem Quellcode ausgeliefert. Die ausfürhende composer.phar wird bei der CI aktuell gezogen. 

## Oracle VM
Entwickelt wird auf einer **VM** mit Ubuntu als OS. VM und Server sind dabei so ähnlich wird nur möglich zu halten. Für eine adequate Geschwindigkeit bei der Darstellung der lokalen Webseiten muss **DKMS** als Service auf der VM installiert werden. Anderenfalls ist die Geschwindigkeit des Lokalen Servers keine Freude.