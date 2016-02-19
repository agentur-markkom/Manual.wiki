#Legend
`→ Work in progress  `
`✓ Ready to use (Testing steht aus)`

# Namespace in PHP
TEUFELS

# Namenskonvention für Extensions
teufels_*

### Config
teufels_cfg_*  
→ teufels_kueche  
✓ teufels_cfg_page  
✓ teufels_cfg_user  
✓ teufels_cfg_typoscript 

### Override
teufels_ovr_\*  
✓ teufels_ovr_metaseo  
✓ teufels_ovr_sourceopt  
teufels_ovr_powermail  
teufels_ovr_formhandler  
teufels_ovr_news    
teufels_ovr_indexedsearch/solr  
teufels_ovr_cssstyledcontent  
✓ teufels_ovr_fluidstyledcontent

### Component general
✓ teufels_cpt_brand  
✓ teufels_cpt_dynamiccontent 

### Component Navigation
teufels_cpt_nav_*  
✓ teufels_cpt_nav_simple  
✓ teufels_cpt_nav_simple_dd    
✓ teufels_cpt_nav_sub      
✓ teufels_cpt_nav_special  
✓ teufels_cpt_nav_anchor  
✓ teufels_cpt_nav_breadcrumb   
✓ teufels_cpt_nav_mobile  
✓ teufels_cpt_nav_mega  
teufels_cpt_nav_giga  
teufels_cpt_nav_language  

### Component Content
**teufels_cpt_cnt_map**  
teufels_cpt_cnt_mapbox  
teufels_cpt_cnt_jqvmap  
**teufels_cpt_cnt_imagelightbox**  
teufels_cpt_cnt_html5video  
✓ teufels_cpt_cnt_falimg    


### Component Bootstrap (HTML und FLUX)
→ **teufels_cpt_cnt_bs_colone** (tbd)  
ah > **teufels_cpt_cnt_bs_coltwo** (tbd)  
→ **teufels_cpt_cnt_bs_colthree** (tbd)  
→ **teufels_cpt_cnt_bs_colfour** (tbd)  
✓ teufels_cpt_cnt_bs_carousel  
✓ teufels_cpt_cnt_bs_falimg   
✓ teufels_vh   
✓ teufels_cpt_cnt_bs_btn  
✓ **teufels_cpt_cnt_bs_btngroup**  
✓ **teufels_cpt_cnt_bs_tab**  
✓ teufels_cpt_cnt_bs_collapsible
→ teufels_cpt_cnt_bs_panels  
teufels_cpt_cnt_bs_...

### Theme
✓ teufels_thm_bs  
✓ teufels_thm_bs_toolkit  
✓ teufels_thm_less  
→ teufels_thm_backendlayout  
✓ teufels_thm_modernizr  
✓ teufels_thm_blazy  
✓ teufels_thm_ie_dinosaurs   
✓ teufels_thm_jq **✓ Performance: Alle (jq) Libs konkatenieren/komprimieren/async laden**  
✓ teufels_thm_jq_anima  
✓ teufels_thm_jq_echo  
✓ teufels_thm_jq_hammer  
✓ teufels_thm_jq_focuspoint  
✓ teufels_thm_jq_transit  
✓ teufels_thm_pace (check inline js)  
✓ teufels_thm_webfontloader   

### Theme Custom
→ **teufels_thm_custom** (Showcase Inhalte)  
**teufels_thm_error**  (404/403/500-Integration)     
**teufels_thm_ie8**    

### Component Custom
teufels_cpt_[...]_custom  

### Component Override
teufels_cpt_[...]_ovr

## Extension Structure
    ├── Configuration
    │   └── TypoScript
    │       ├── setup.txt
    │       ├── constants.txt
    │       ├── Constants
    │       │   └── Development
    │       │   └── Production
    │       └── Setup
    │           └── Development
    │           └── Production
    └── Resources
        ├── Private
        │   └── Language
        │   │   ├── translation_db.xlf
        │   │   └── translation.xlf
        │   │   └── de.translation.xlf
        │   └── Assets
        │       └── Less
        │           └── lowerCamelCase.less
        ├── Public
        │   └── Assets
        │       └── Js
        │           └── lowerCamelCase.js

## Next Steps <code>ET 30.10.15</code>
1. Exemplarische Extension <code>teufels_thm_bs</code> umsetzen und validieren.
2. Baustelle in oben definierte Extensions überführen.
3. Installer (im besten Fall Composer basiert) richtet vollständiges System ein.

## Further Steps
1. Workshop Git und Vagrant.
2. Umsetzung Git Workflow und Einrichtung Vagrant. <code>ET 30.11.15</code>
3. Umsetzung spezieller Extensions (Bewerbung, etc.) und Integration in Baukasten. 