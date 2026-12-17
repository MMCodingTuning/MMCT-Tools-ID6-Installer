# MMCT Tools – ID6 Apps Installer

[Die neueste Windows-x64-Version herunterladen](https://github.com/MMCodingTuning/MMCT-Tools-ID6-Installer/releases/latest/download/MMCT-Tools-ID6-Installer.exe).

Dies ist die deutsche MMCT-Tools-Ausgabe des ID6Apps-Installers. Das Programm läuft lokal auf deinem Windows-PC und verbindet sich von dort über einen unterstützten ENET- oder MHD-WLAN-Adapter mit dem Fahrzeug. Diese GitHub-Seite ist kein browserbasierter Web-Installer.

## Installation

1. Lade die EXE herunter und starte sie auf dem PC.
2. Aktiviere den temporären SSH-Zugang und verbinde den passenden Adapter.
3. Prüfe im Installer die Kompatibilität, bevor du Apps auswählst.
4. Halte das Fahrzeug während Installation und Neustart von iDrive geparkt.

Die EXE ist nicht Authenticode-signiert; Windows kann deshalb eine SmartScreen-Warnung anzeigen. Prüfe die SHA-256-Prüfsumme in den Release-Hinweisen, wenn du die Datei verifizieren möchtest.

## Apps und Funktionen

- **Fahranzeigen:** Ladedruckanzeigen, Schaltanzeige, Beschleunigungsmessung, Warmlaufanzeige, Leistungsanzeige und Hybridübersicht.
- **Fahrzeugwerkzeuge:** Motorfehlercodes, Partikelfilterstatus, Allradsteuerung (experimentell), Lichtmuster, ID6-App-Aktualisierungen und Abgasklappensteuerung.
- **Tuning:** MHD+-Paket, Bootmod3-Paket oder MG Flasher.
- **Weitere Apps:** iDrive-Erscheinungsbild und Düsenspiel.
- **Projektion:** Android Auto per USB, CarPlay-Navigation im HUD und Apple CarPlay per USB.

Die Verfügbarkeit hängt von Steuergerät, Firmware und Ausstattung ab. Die Prüfung im Installer ist maßgeblich; die Liste ist keine Zusicherung für jedes BMW-Modell.

## Herkunft und Lizenz

Diese deutsche Ausgabe wurde von MMCT Tools lokalisiert und verpackt und basiert auf [inotbarnacle/iDriveDeck](https://github.com/inotbarnacle/iDriveDeck). Sie beansprucht nicht die Urheberschaft am Originalprojekt oder an Drittanbieter-Apps. Originale Urheber- und Lizenzhinweise bleiben erhalten. Siehe [LICENSE](LICENSE) und das Lizenz-/Hinweispaket im neuesten Release.

Beschriftungen der App-Menüs, die in XML-Dateien definiert sind, werden übersetzt. Interne IDs, Fahrzeugprofile, Messwerte und Einheiten bleiben aus Kompatibilitätsgründen erhalten. Texte in nativen Binärdateien, Grafiken und externen Apps werden nicht automatisch lokalisiert.