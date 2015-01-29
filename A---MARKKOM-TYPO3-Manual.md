> `gk <gk@markkom.de>`, `ah <ah@markkom.de>`, `hd <hd@markkom.de>`, `tb <tb@markkom.de>`, `hk <hk@markkom.de>`

## MARKKOM CMS Manual

Zum Einsatz kommt `Stand 1501` TYPO3 CMS in der jeweils aktuellen Version <code>6.2.x</code>. 

Das `MARKKOM CMS Manual` dokumentiert die vordefinierte Struktur eines TYPO3 Projekts und den von MARKKOM entwickelten CMS-Baukasten. Die vorgegebene Struktur soll als `Living Standard`verstanden werden, den wir gemeinsam leben und weiterentwickeln.

> Ziel ist eine Vereinheitlichung aller (zukünftigen) Projekte und eine damit einhergehende bessere Wartbarkeit der von MARKKOM umgesetzten Projekte insgesamt.

### Schritt für Schritt zum fertigen Projekt

Betrachten wir im folgenden die Schritte, die ein Projekt im Laufe seiner Entwicklung durchschreitet.

#### Vorbereitung

Zunächst legen wir per `SSH` oder `FTP` einen Ordner `domain.typo3-6-2.de` im Verzeichnis `~/webseiten/hosted` an. Dort legen wir für die kommende Entwicklung des HTML-Prototypen einen Ordner `prototype` an.


    # Bash
    ssh markkom.de
    mkdir ~/webseiten/hosted/domain.typo3-6-2.de
    mkdir ~/webseiten/hosted/domain.typo3-6-2.de/prototype

> `Bash Befehle`

    # Folders
    ~
    └── webseiten
        └── hosted
            └── domain.typo3-6-2.de
                └── prototype

> `Ordnerstruktur`

Im alten [DF-Backend](https://admin.df.eu/) oder im neuen [Reseller Professional](http://df.markkom.de/) legen wir eine Domain `prototype.domain.typo3-6-2.de` an. Der Document Root zeigt auf `~/webseiten/hosted/domain.typo3-6-2.de/prototype`. 

Ein FTP-Account für das Projekt wird auf den Ordner `/webseiten/hosted/domain.typo3-6-2.de` angelegt. Wir verwenden intern Filezilla. Für einen reibungslosen Ablauf von Up- und Downloads muss die Verbindung auf `aktiv` eingestellt werden.

     # Benutzer
     58799-domain.typo3-6-2.de
     # Passwort
     [min. 20 Zeichen, Groß-/Kleinbuchstaben, Zahlen und Sonderzeichen]
     # Server
     ftp.markkom.de

> `FTP Account`