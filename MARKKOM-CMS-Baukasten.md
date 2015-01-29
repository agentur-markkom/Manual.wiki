Unter `migrations` werden beispielsweise bei der Onlinestellung einer Seite, oder beim Anlegen eines Entwicklungsstands anfallende MySQL-Dumps der Datenbank(en) abgelegt.

### MARKKOM Extensions

Fünf von uns entwickelte Extensions bilden den Rahmen für unseren `sogenannten CMS-Baukasten`. 

`[1]  EXT:t2config` 

`[2]  EXT:t2page` 

`[2a] EXT:t2pagecustom` 

`[3]  EXT:t2content`

`[3a] EXT:t2contentcustom`




Im Ordner `prototype`  wird der HTML-Prototyp eines Projekts angelegt. 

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

    	