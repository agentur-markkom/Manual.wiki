## Projekt Struktur

### Vor der Installation

Ausgehend von unserer DF-Umgebung:
    
    webseiten
    └── hosted
        └── domain.tld[.typo3-6-2.de]
            ├── prototype_initialize.sh [1a]
            └── prototype_install.sh [1b]

<code>[1a]</code> Initialisierung der Ordnerstruktur und Vorbereitung der Installation von TYPO3  

    # Bash
    cd ~/webseiten/hosted/domain.tld[.typo3-6-2.de]
    sh prototype_initialize.sh

Anschließend kann TYPO3 installiert werden.  

Als Benutzername für den "Admin-Account" wird in Anlehnung an den Debian Superuser <code>sudo</code> vergeben. 

Vor Ausführung <code>[1b]</code> muss im TYPO3 Backend der Backend-User <code>_cli_lowlevel</code> angelegt werden, der u.a. die scriptbasierte Installation von Extension über die Bash ermöglicht, die im zweiten Step genutzt wird. Als Passwort kann hier das TYPO3-Passwort verwendet werden.

<code>[1b]</code> Installation der Basis-Extensions und Initialisierung der <code>AdditionalConfiguration.php</code>

    # Bash
    cd ~/webseiten/hosted/domain.tld[.typo3-6-2.de]
    sh prototype_install.sh


### Nach der Installation

Grundstruktur eines TYPO3-Projekts (siehe untenstehendes Code-Beispiel)

    /* generated with tree . */
    domain.tld[.typo3-6-2.de]
    └── typo3_src
    │   └── typo3_src-6.2.x
    └── migrations
    └── development
    └── production
    └── prototype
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
#           │   ├── t2config [1]
#           │   ├── t2page [2]
#           │   ├── t2pagecustom [2a]
#           │   ├── t2content [3]
#           │   ├── t2contentcustom [3a]
           │   └── vhs
           ├── l10n
           ├── LocalConfiguration.php
           └── AdditionalConfiguration.php


