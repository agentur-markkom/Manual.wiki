## Projekt Struktur

Betrachten wir zunächst die grundlegende Ordner-Struktur eines Projekts.

    /* generated with tree . */
    /
    └── typo3_src
    │   └── typo3_src-6.2.x
    └── migrations
    └── prototype
    └── production
    └── development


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


