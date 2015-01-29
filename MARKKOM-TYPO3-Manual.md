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
     # Passwort (min. 20 Zeichen, Groß-/Kleinbuchstaben, Zahlen und Sonderzeichen)
     ********************
     # Server
     ftp.markkom.de

> `FTP Account`

Unter `migrations` werden beispielsweise bei der Onlinestellung einer Seite, oder beim Anlegen eines Entwicklungsstands anfallende MySQL-Dumps der Datenbank(en) abgelegt.

### MARKKOM Extensions

Fünf von uns entwickelte Extensions bilden den Rahmen für unseren `sogenannten CMS-Baukasten`. 

`[1]  EXT:t2config` 

`[2]  EXT:t2page` 

`[2a] EXT:t2pagecustom` 

`[3]  EXT:t2content`

`[3a] EXT:t2contentcustom`

### Projekt Struktur

Betrachten wir zunächst die grundlegende Ordner-Struktur eines Projekts.

    /* generated with tree . */
    /
    └── typo3_src
    │   └── typo3_src-6.2.x
    └── migrations
    └── prototype
    └── production
    └── development



Im Ordner `prototype`  wird der HTML-Prototyp eines Projekts angelegt. 

        ├── typo3_src -> ../typo3_src/typo3_src-6.2.x
        ├── typo3 -> typo3_src/typo3
        ├── index.php -> typo3/index.php [*]
        ├── fileadmin
        │   └── internal
        │       ├── markkom_extension_a
        │       └── ...
        │   └── external
        │       ├── tx_news
        │       └── ...
        └──  typo3conf
           ├── ext
           │   ├── builder
           │   ├── fluidcontent
           │   ├── fluidpages
           │   ├── flux
           │   ├── t2config [1]
           │   ├── t2page [2]
           │   ├── t2pagecustom [2a]
           │   ├── t2content [3]
           │   ├── t2contentcustom [3a]
           │   └── vhs
           ├── l10n
           ├── LocalConfiguration.php
           └── AdditionalConfiguration.php




#### Legende

> rdvdbtszbz

`[*] index.php`
Basis index.php
Symlinks auf Dateien sind Bei Domainfactory leider nicht möglich. 
Daher inkludieren wir die index.php via `<?php require_once('typo3_src/index.php') ?>`

`[1] EXT:t2config`
Basiskonfiguration für TYPO3

Hier werden alle Basiskonfigurationen (TypoScript, TsConfig Page und User) vorgenommen. 
Auch werden hier die Standard SEO-Einstellungen (für die EXT:metaseo) vorgenommen.
Daneben werden Standard TypoScript Module (Navigation, Breadcrumb...) definiert. 
    
    [2] EXT:t2page
        Basis Template/BackendLayout Konfiguration
            Hier werden wir die Basis Einstellungen für die Page-Templates zusammengefasst.
            Daneben werden alle Standard-Libraries (Bootstrap, jQuery, jQuery Transit...) eingebunden.
        
    [2a] EXT:t2pagecustom
        Kundenspezifische Templates/Backend Layouts

    [3] EXT:t2content
        Fluid-Content-Element Sammlung
        
    [3a] EXT:t2contentcustom
        Kundenspezifische Konfiguration der EXT:t2content Elemente und Content Elemente

    	