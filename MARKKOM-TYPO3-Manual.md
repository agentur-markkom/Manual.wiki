# MARKKOM CMS Manual
<code>
    v.0.0.15.01.23
</code>

## TYPO3 6.2

Zum Einsatz kommt (<code>Stand 01/15</code>) TYPO3 CMS in der Version <code>6.2.x</code>. Das `MARKKOM CMS Manual` dokumentiert die vordefinierte Struktur eines TYPO3 Projekts und den von MARKKOM entwickelten CMS-Baukasten.

### Basis Extensions

Wir setzen fünf von MARKKOM entwickelte Extensions (Baukasten) ein: 

`[1]  EXT:t2config`, 

`[2]  EXT:t2page`, 

`[2a] EXT:t2pagecustom`, 

`[3]  EXT:t2content`,

`[3a] EXT:t2contentcustom`.

### Projekt Struktur

Betrachten wir zunächst die Ordner-Struktur eines Projekts.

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
        │   └── internal
        │       ├── markkom_extension_a
        │       └── ...
        │   └── external
        │       ├── tx_news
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


***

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

    	