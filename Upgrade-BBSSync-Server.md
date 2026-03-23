# Ein Update für BBSSync Server einspielen

Es sollte vorher immer ein Backup des Gesamten Servers erstellt werden, damit die Konfiguration wieder hergestellt werden kann.

1. Klonen Sie das Repository:  
   `git clone https://github.com/zipposativ/bbssync.git`  
   Danach wechseln Sie in das Verzeichnis:  
   `cd bbssync`
2. Machen Sie das Upgradeskript ausführbar:  
   `chmod +x upgrade.sh`  
   Anschließend starten:  
   `./upgrade.sh` oder `sh upgrade.sh`

Der Webserver wird während des Upgrades abgeschaltet. Es wird immer eine Sicherheitskopie der letzten Version im Verzeichnis `/var/bbssync/backup` hinterlegt. Bei einem erneuten Upgrade wird diese Version gelöscht und überschrieben.

## Besonderheiten
Bei dem Upgrade über das Upgrade Script werden die NGINX und Samba konfigurattion **NICHT** getauscht, wenn man hier ein Upgrade der Konfiguration vornehmen möchte/muss, muss dies händisch passieren