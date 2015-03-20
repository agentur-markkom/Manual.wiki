## MARKKOM CMS Manual

Zum Einsatz kommt `Stand 1501` TYPO3 CMS in der jeweils aktuellen Version <code>6.2.x</code>. 

Das `MARKKOM CMS Manual` dokumentiert die vordefinierte Struktur eines TYPO3 Projekts und den von MARKKOM entwickelten CMS-Baukasten. Die vorgegebene Struktur soll als `Living Standard`verstanden werden, den wir gemeinsam leben und weiterentwickeln.

> Ziel ist eine Vereinheitlichung aller (zukünftigen) Projekte und eine damit einhergehende bessere Wartbarkeit der von MARKKOM umgesetzten Projekte insgesamt.

## Already ready ;)

- [x] Installationsscripte Prototype (initialize, install)  
    - [x] .htaccess
    - [x] robots.txt (inkl. Prüfung)
    - [x] index.php
    - [x] AdditionalConfigurations.php (Leere DB-Verbindungen)
    - [x] Vorinstallierte Extensions:
        - [x] extern:
            - [x] meteseo
            - [x] vhs
            - [x] flux
            - [x] fluidcontent
    * intern:
      * t2config
      * t2page
      * t2pagecustom
      * t2content
      * t2contentcustom

* Stages:
  * Prototype
  * Development
  * Production

* Css-, Js-Concatenation (abhängig von der aktuellen Stage) und gzip-Compression
* Löwenheader ;)

* Integration Less Css Preprocessor (t2page)

* Integration Basis-Libraries
  * Bootstrap (Css, Js)
    * Bootstrap Konfiguration über TS-Constants
    * Basis Theme (t2page)
      * Bootstrap Defaults
      * MARKKOM Defaults (Klassen, Variablen, Mixins)
    * Custom Theme (t2pagecustom)
      * Overrides für die Default-Werte
  * jQuery
    * Transit (optional)
    * Echo Lazyloading (optional)
    * Focuspoint
    * Blend (Effekte wie Multiply...)
  * modernizr
  * html5shiv
  * respond
  * wpfix

* Integration Dateibasierte BackendLayouts (t2pagecustom)
  * Fluidtemplates (mit TYPO3 Core-Funktionalität)

* Vordefinierte lib. Elemente 
  * Navigationen 
    * Klassen und Einstiegspunkte über TS-Constants oder data=""
      * Simple Navigation (EntryLevel)
      * Special Navigation (pid)
      * Subnavigation
      * Navigation mit Dropdown
      * Mobile Hamburger Navigation
  * Dynamic Content
  * Dynamic Content Slide (=-1)

* TS Configurationen
  * Css Styled Content Images (RWD Klassen, Lazyloading,...)

* Vordefinierte Fluid-Content-Elemente
  * Columns
    * 50/50
    * 33/33/33
    * 25/25/25/25
  * FAL-Image Modul (inkl. Focuspoint und Blend)
  * Basic Carousel
