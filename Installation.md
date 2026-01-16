# BBSSync
## BBSSync Windows Agent
Der Windows Agent von BBSSync läuft als Dienst und liest die Datensicherung von BBS Planung ein. Aus den Sicherungsdateien werden die Felder `vname`, `nname`, `fax` und `kl_name` übernommen und an die REST-API von BBSSync gesendet. Grundlage dafür sind die Dateien `SK_SIL.TXT` und `SK_ABL.TXT`.

### Installation BBSSync Windows Agent
1. Laden Sie im Bereich *Releases* die aktuelle Version des BBSSync Windows Agent herunter. Die Datei liegt als ZIP vor.
2. Entpacken Sie das Archiv direkt auf Laufwerk C.
3. Öffnen Sie das entpackte Verzeichnis und starten Sie dort eine PowerShell mit Administratorrechten.
4. Legen Sie den Dienst an:  
   `sc create BBSSync displayname= "BBSSync Windows Agent" binpath= "C:\BBSSync Windows Agent\BBSSync.exe"`  
   Falls Sie das Verzeichnis geändert haben, passen Sie den Pfad an.
5. Bearbeiten Sie die Datei `BBSSync.ddl.config`. Tragen Sie die Pfade zu den Sicherungsdateien ein, ergänzen Sie den Token und setzen Sie die URL Ihres Servers, etwa `https://10.10.0.2/bbssync/api.php`.
6. Öffnen Sie die Windows Dienstverwaltung und starten Sie den neuen Dienst.

## BBSSync Server

### Installation BBSSync Server
1. Klonen Sie das Repository:  
   `git clone https://github.com/zipposativ/bbssync.git`  
   Danach wechseln Sie in das Verzeichnis:  
   `cd bbssync`
2. Machen Sie das Installationsskript ausführbar:  
   `chmod +x install.sh`  
   Anschließend starten:  
   `./install.sh` oder `sh install.sh`
3. Während der Installation werden Sie nach einem SMB-Passwort gefragt. Legen Sie es fest. Sie können es später jederzeit mit  
   `smbpasswd bbssync`  
   neu setzen.
4. Rufen Sie anschließend die Weboberfläche auf:  
   `https://<IPv4>/bbssync/`  
   Der Zugriff ist ausschließlich per HTTPS möglich.

### Ein Update für BBSSync Server einspielen
1. Klonen Sie das Repository:  
   `git clone https://github.com/zipposativ/bbssync.git`  
   Danach wechseln Sie in das Verzeichnis:  
   `cd bbssync`
2. Machen Sie das Upgradeskript ausführbar:  
   `chmod +x upgrade.sh`  
   Anschließend starten:  
   `./upgrade.sh` oder `sh upgrade.sh`

Der Webserver wird während des Upgrades abgeschaltet. Es wird immer eine Sicherheitskopie der letzten Version im Verzeichnis `/var/bbssync/backup` hinterlegt. Bei einem erneuten Upgrade wird diese Version gelöscht und überschrieben.