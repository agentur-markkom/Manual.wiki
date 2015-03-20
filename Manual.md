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
        - [x] intern:
            - [x] t2config
            - [x] t2page
            - [x] t2pagecustom
            - [x] t2content
            - [x] t2contentcustom

- [x] Stages:
    - [x] Prototype
    - [x] Development
    - [x] Production

- [x] Css-, Js-Concatenation (abhängig von der aktuellen Stage) und gzip-Compression
- [x] Löwenheader ;)

- [x] Integration Less Css Preprocessor (t2page)
- [x] ViewHelper
    - [x] Multiply EffektMultiply Effekt

- [x] Integration Basis-Libraries
    - [x] Bootstrap (Css, Js)
    - [x] Bootstrap Konfiguration über TS-Constants
    - [x] Basis Theme (t2page)
          - [x] Bootstrap Defaults
          - [x] MARKKOM Defaults (Klassen, Variablen, Mixins)
    - [x] Custom Theme (t2pagecustom)
          - [x] Overrides für die Default-Werte
    - [x] jQuery
        - [x] Transit (optional)
        - [x] Echo Lazyloading (optional)
        - [x] Focuspoint
    - [x] modernizr
    - [x] html5shiv
    - [x] respond
    - [x] wpfix

- [x] Integration Dateibasierte BackendLayouts (t2pagecustom)
  * Fluidtemplates (mit TYPO3 Core-Funktionalität)

- [x] Vordefinierte lib. Elemente 
    - [x] Navigationen 
        - [x] Klassen und Einstiegspunkte über TS-Constants oder data=""
            - [x] Simple Navigation (EntryLevel)
            - [x] Special Navigation (pid)
            - [x] Subnavigation
            - [x] Navigation mit Dropdown
            - [x] Mobile Hamburger Navigation
    - [x] Dynamic Content
    - [x] Dynamic Content Slide (=-1)

- [x] TS Configurationen
    - [x] Css Styled Content Images (RWD Klassen, Lazyloading,...)

- [x] Vordefinierte Fluid-Content-Elemente
    - [x] Columns
        - [x] 50/50
        - [x] 33/33/33
        - [x] 25/25/25/25
    - [x] FAL-Image Modul (inkl. Focuspoint und Blend)
    - [x] Basic Carousel
