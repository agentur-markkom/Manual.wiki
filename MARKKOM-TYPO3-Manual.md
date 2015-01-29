# MARKKOM CMS Manual
<code>
    v.0.0.15.01.23
</code>

## TYPO3 6.2

Aktuell <code>150123</code> setzen wir die TYPO3 CMS Version <code>6.2.x</code> ein. Das <code>MARKKOM CMS Manual</code> dokumentiert die Struktur eines TYPO3 Projekts.

### Projekt Struktur

    // generated with tree .
    /
    └── migrations
    └── typo3_src
    └── prototype
    └── development
    └── production
        ├── typo3_src -> ../typo3_src/TYPO3.CMS-6-2-x
        ├── typo3 -> typo3_src/typo3
        ├── fileadmin
        │   └── admin
        │       ├── ...
        │       └── ...
        ├── index.php -> typo3/index.php [*]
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

    [*] index.php
        Basis index.php
            Symlinks auf Dateien sind Bei Domainfactory leider nicht möglich. 
            Daher inkludieren wir die index.php via "<?php require_once('typo3_src/index.php') ?>"
        
    [1] EXT:t2config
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

    	
### Basis Extensions

Aktuell kommen fünf von MARKKOM entwickelte Extensions (Baukasten) zum Einsatz - <code>EXT:t2config [1]</code>, <code>EXT:t2page [2]</code>, <code>EXT:t2pagecustom [2a]</code>, <code>EXT:t2content [3]</code> und <code>EXT:t2contentcustom [3a]</code>.

for our predefined page templates and flexible content elements. These were first generated using <code>EXT:builder</code>. Both extensions depend on <code>EXT:vhs</code> and <code>EXT:fluidpages</code> respectively <code>EXT:fluidcontent</code>.