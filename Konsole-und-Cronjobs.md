Cronjobs werden zeitgesteuert asugelöst. Dafür werden Konsolenbefehle der Nakade App benötigt. Welche Konsolenbefehle es gibt, kann man über ff. Befehl herausfinden:

    `php /var/www/nakade/public/index.php *`

Aufgelistet werden alle zur Verfügung stehenden Befehle und ob Parameter mitübergeben werden können. Natürlich muss die Information auch eingepflegt werden. Die Beschreibung findet man in der Module.php des jeweiligen Moduls in der Funktion **::getConsoleUsage()**.

Die Logik der Befehler findet man im **Command-Verzeichnis** des Moduls. 

Eine Vielzahl der Konsolenbefehle lösen zeitabhängige Events aus, wie zB _Erinnerungsmails_ verschicken.  
Welche Befehle zur welcher Zeit ausgeführt werden, steht in der _crontab_:

    `sudo su www-data`
    `crontab -e`