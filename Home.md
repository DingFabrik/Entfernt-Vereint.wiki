Welcome to the Entfernt-Vereint wiki!

# Anleitung zur Installation
Achtung: Der Laptop wird komplett neu aufgesetzt, vorhandene Daten werden gelöscht!!
### Software-Download
* Download von Xubuntu 32 bit hier unter [http://ftp.uni-kl.de/pub/linux/ubuntu-dvd/xubuntu/releases/18.04/release/xubuntu-18.04.4-desktop-i386.iso](http://ftp.uni-kl.de/pub/linux/ubuntu-dvd/xubuntu/releases/18.04/release/xubuntu-18.04.4-desktop-i386.iso)
### Schreiben der ISO auf USB-Stick
* Unter Linux: Doppelklick auf die ISO und dann per Medienwiederherstellung auf Stick brennen
* Unter Windows oder Linux: Brennen mit https://www.balena.io/etcher
### Booten vom USB-Stick (bei den meisten Laptops nach dem einschalten F12 drücken), Sprache Deutsch wählen und Start der Installation (komplette Festplatte verwenden, alle vorhandenen Daten werden gelöscht). Den Anweisungen auf dem Bildschirm folgen.
* Während der Installation den Download von Aktualisierungen erlauben
* Nutzer & Rechnername und Passwort eingeben
* Option Autologin "Automatisch anmelden" auswählen
* Abwarten bis die Installation abgeschlossen ist, Reboot.
* Konsole Öffnen (STRG + T)
** sudo apt-get update
** sudo apt-get upgrade -y
** sudo apt-get install git
** sudo apt-get install python3-tk
** sudo apt-get install chromium-browser
* Chromium starten und Einstellungen auswählen
** Standardbrowser → Als Standard-Browser festlegen
** Darstellung → "Titelleiste und Ränder des Systems verwenden" → Deaktivieren
** Datenschutz & Sicherheit → Website-Einstellungen
** Kamera → Nicht nachfragen
** Mikrofon → Nicht nachfragen
* Konsole Öffnen (STRG + T)
** git clone https://github.com/dingfabrik/Entfernt-Vereint.git
** cd Entfernt-Vereint/
** python3 menu.py (dann das Programm wieder schließen)
** Nun die namen.txt editieren (nano namen.txt)
** Name der Einrichtung
** Namen der Bewohner oder Fantasienamen
** Speichern per (STRG + O) Schließen per (STRG + X)
* Anydesk installieren (optional für Fernwartung)
** Download https://anydesk.com/de/downloads/linux → Debian / Ubuntu / Mint (32 Bit)
** DEB-Paket anklicken
** Installieren (sudo passwort eingeben)
** Rotes Icon oben rechts anklicken
** 4 Striche oben rechts → Settings → Security
** Unlock Security Settings -(sudo passwort eingeben)
** Allow allways
** Allow unattended access
** Passwort vergeben
** allow other computers to save login information for this computer → Deaktivieren
** (optional) Knownhosts
* für den Autostart
** Konsole öffnen
** cp ./Entfernt-Vereint/start_jits.sh ./
Im Verzeichnis /home/<username>/ wird eine Datei  start_jitsi.sh erstellt mit folgendem Inhalt:
#!/bin/bash
cd /home/dingfabrik/pyJitsiopen
python3 menu.py
diese Datei mit chmod +x start_jitsi.sh  ausführbar machen
es wird eine Datei erstellt mit nachfolgendem Inhalt sudo nano /etc/xdg/autostart/jitsiStart.desktop  
[Desktop Entry]
Type=Application
Name=JitsiStart
Comment=Start for Jitsi
Exec=/home/dingfabrik/start_jitsi.sh
Terminal=FALSE
→ Start → Energieverwaltung → Bei Betätigung Ein/Aus → Herunterfahren
 →Chrome-Schlüsselbund Abfragen unterbinden
a. im Terminal:    sudo nano /etc/pam.d/lightdm
b. in dieser Datei folgende Zeilen auskommentieren
  #auth optional pam_gnome_keyring.so
  #session optional pam_gnome_keyring.so auto_start 
Da obige Methode nicht funktioniert:
sudo apt-get install aptitude
sudo aptitude remove gnome-keyring
(mit apt-get werde zu viele Abhängigkeiten mit entfernt   hat leider auch nicht funktioniert
Lösung: die Dateien unter .local/share/keyring  löschen
Chromium starten
Man wird nach einem Passwort für keyring gefragt, diese Abfrage mit Enter bestätigen (ohne Eingabe eines Passworts) siehe https://www.linuxmintusers.de/index.php?PHPSESSID=ec07bbb2e926b8bf2c48d621050e62e5&topic=41026.msg582548#msg582548
Verhindern, dass Chromium immer wieder google calendar extentions installiert haben will
das Aufpoppen kommt vom jeweiligen Jitsi Server, der einen dazu bringen will, seine Chromium App zu installieren, bei manchen Servern kann man das wiederholte nachfragen unterbinden
Zur Benutzung der Jitsi App (https://play.google.com/store/apps/details?id=org.jitsi.meet&hl=de) (https://apps.apple.com/de/app/jitsi-meet/id1165103905)
wenn man den Link in den Browser des Smartphones / Tabletts eingibt, wird man gefragt, ob man die App instalieren oder öffnen möchte
man kann die App auch im Desktop Mode des Smartphone Browser benutzen
