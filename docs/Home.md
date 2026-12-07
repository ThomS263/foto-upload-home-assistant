# Foto-Upload für Home Assistant

Dieses öffentliche Repository enthält zwei getrennte Komponenten:

- Das **Home-Assistant-Add-on** betreibt den vollständigen Foto-Upload-Server anstelle von CasaOS.
- Die **HACS-Integration** verbindet Home Assistant mit einem bereits laufenden Server.

HACS, Hassfest, Python-Syntax und der Add-on-Container werden bei Änderungen automatisch geprüft.

| Komponente | Version | Aufgabe |
| --- | --- | --- |
| HACS-Integration | 1.8.0 | Überwacht Server, Speicher, Alben, Uploads, Sicherungen und Freigabelinks mit übersetzten Entitätsnamen |
| Home-Assistant-Add-on | 4.0.0 | Betreibt den vollständigen Foto-Upload-Server inklusive Aufbewahrungsregeln und verschlüsselter Sicherungen |

Für die sichere Verbindung kopierst du in der Foto-Upload-Verwaltung unter **Sicherheit, Funnel & Updates** den nur lesbaren Home-Assistant-Status-Token. Home Assistant fragt bei einem ungültigen Schlüssel automatisch erneut danach.

![Mobile Add-on-Weboberfläche](images/addon-mobile.png)

- [Installation mit HACS](Private-Testinstallation.md)
- [Releases und Wartung](HACS-Veröffentlichung.md)
- [Automationen](Automationen.md)
- [Fehlerbehebung](Fehlerbehebung.md)
