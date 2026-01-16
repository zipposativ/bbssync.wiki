# BBSSync Server Webinterface & SMB Freigabe
---

**⚠️INFORMATION⚠️**

BBSSync Server funktioniert nur mit **LDAPS (Secure)**. Ein Betrieb über unverschlüsseltes LDAP verhindert die Vergabe von Passwörtern für Benutzer. TLS wird derzeit nicht unterstützt.

---

Im Adminpanel unter `System Settings` kann der Sync-Typ `Microsoft/OpenLDAP Active Directory` ausgewählt werden. Hier müssen die Anmeldedaten für den LDAP-Benutzer hinterlegt werden.
Der Server stellt eine **SMB-Freigabe** bereit. Diese kann unter Windows eingebunden werden, um Schülerdaten im PDF-Format bereitzustellen:

1. Öffnen Sie den Windows Explorer.
2. Rechtsklick auf **Dieser PC** → **Netzwerklaufwerk verbinden...**
3. Geben Sie folgenden Pfad ein: `\\<IP oder Hostname>\bbssync`.

In der Freigabe gibt es Unterordner für jede Klasse. In den Unterordnern befinden sich die PDFs für jeden Schuüler im Format: `<Vorname>_<Nachname>.pdf`.

<img width="2556" height="1271" alt="zugangsdaten" src="https://github.com/user-attachments/assets/e0e6c449-a0be-44ac-8c30-9aec2f32b1d4" />

## Benutzervariabel
BBSSync ist so konzipiert, dass Benutzer variable erstellt werden können.
<img width="1985" height="974" alt="users" src="https://github.com/user-attachments/assets/938361fb-d770-479f-9b62-3ff0313750a1" />


## BBS-Planung Besonderheiten
---

**⚠️INFORMATION⚠️**

In BBS-Planung muss bei dem Schüler eine inviduelle Nummer in das FAX-Feld eingetragen werden. Die Schüler-Nr. kann nicht genutzt werden. Sobald ein Schüler in Abgänger verschoben wird, erhält er eine neue Schüler-Nr. Daher wird als Primärattribut das FAX-Feld genutzt.

---