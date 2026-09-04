<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/9b374b63-7f9b-422f-924e-f8ca3a1aae5c"/>
  </picture>
</div>

**Le Module TIC peut être rendu compatible pour fonctionner avec l'environnement [Home Assistant](https://www.home-assistant.io/)**, un logiciel gratuit et open-source qui centralise et automatise tous les appareils connectés de la maison sur une seule interface.

> ⚠️ Je pars du principe qu'une installation **Home Assistant est déjà déployée sur votre installation** et que **vous n'êtes pas en mesure de [flasher l'ESP01](https://github.com/bastoon577-lang/Module_TIC/wiki/Software#flasher-lesp01)** pour effectuer la migration vers la compatibilité Home Assistant.
Je vous donne donc ici les moyens d'effectuer la migration sans avoir à flasher l'ESP01, néanmoins, attention, le retour en arrière n'est pas simple !

*******
Table des matières
 1. [Installer le Module TIC sur votre réseau](#Install) 
 2. [Installation de ESPHome](#ESPHome)
 3. [Génération du firmware](#Build)
 4. [Mise à jour du Module TIC](#Update)
*******

<div id='Install'/>

## Installer le Module TIC sur votre réseau

Effectuez le déploiement du Module TIC sur votre réseau en suivant la procédure de [Configuration-et-utilisation-du-Module-TIC](https://github.com/bastoon577-lang/Module_TIC/wiki/Configuration-et-utilisation-du-Module-TIC#configuration-du-module-tic).
Celui-ci doit être accessible sur le réseau et vous permettre de consulter les données issues du compteur Linky.

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/760f074a-3b25-49a7-9fab-c1d0f2d6595d"/>
  </picture>
</div>

<div id='ESPHome'/>

## Installation de ESPHome

Dans l'interface de Home Assistant, installez l'application **ESPHome**:
<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/ab4bef05-8cfb-4c42-b610-eaa2d195fa32"/>
  </picture>
</div>

<div id='Build'/> 

## Génération du firmware

Générer le **firmware compatible avec Home Assistant** en utilisant l'application **ESPHome** (installée précédemment) en prenant soins :
* D'injecter le fichier YAML ci-dessous,
* De modifier vos SSID/Clé Wifi,
* De cliquer sur "Télécharger le binaire du firmware",
* De télécharger le firmware.

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/3421fe4a-048d-44af-b646-c666425dc243"/>
  </picture>
</div>

**Fichier .YAML:**
```
# Board: Generic ESP8266 Board (Generic)
# Definition: definitions/boards/generic-esp8266/manifest.yaml

esphome:
  name: moduletic
  friendly_name: moduletic

esp8266:
  board: esp01_1m

# logger désactivé sur le port série car GPIO3 (RX) sert au Linky
logger:
  baud_rate: 0 # Désactive l'écriture sur le port série (RX/TX)
  
api:
  encryption:
    key: "nSN3O2k2vJQF/manp1gNaaKbBh+/YFRb8zR41Hzk0a0="

ota:
  - platform: esphome

# ==========================================
#  CONFIGURATION WI-FI ET GESTION DES CLIGNOTEMENTS
# ==========================================

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:
    ssid: ModuleTIC
    password: ModuleTIC
  on_connect:
    then:
      - lambda: |-
          id(clignotement_interval).stop_poller();
          id(clignotement_interval).set_update_interval(1000);
          id(clignotement_interval).start_poller();
  on_disconnect:
    then:
      - lambda: |-
          id(clignotement_interval).stop_poller();
          id(clignotement_interval).set_update_interval(250);
          id(clignotement_interval).start_poller();

captive_portal:

# ==========================================
#  CONFIGURATION TÉLÉINFO LINKY (HISTORIQUE)
# ==========================================

uart:
  id: uart_bus
  rx_pin:
    number: GPIO3
    mode:
      input: true
      pullup: true
    inverted: true
  baud_rate: 1200
  data_bits: 7
  parity: EVEN
  stop_bits: 1
  rx_buffer_size: 512

# Composant Téléinfo
teleinfo:
  id: myteleinfo
  historical_mode: true
  update_interval: 500ms

# --- Capteurs Numériques ---
sensor:
  - platform: teleinfo
    tag_name: "PAPP"
    name: "Puissance Apparente"
    unit_of_measurement: "VA"
    icon: mdi:flash

  - platform: teleinfo
    tag_name: "HCHP"
    name: "Index HP"
    unit_of_measurement: "Wh"
    device_class: "energy"
    state_class: "total_increasing"

  - platform: teleinfo
    tag_name: "HCHC"
    name: "Index HC"
    unit_of_measurement: "Wh"
    device_class: "energy"
    state_class: "total_increasing"

  - platform: teleinfo
    tag_name: "IINST"
    name: "Intensité Instantanée"
    unit_of_measurement: "A"
    icon: mdi:current-ac

  - platform: teleinfo
    tag_name: "IMAX"
    name: "Intensité Maximale"
    unit_of_measurement: "A"
    icon: mdi:current-ac

  - platform: teleinfo
    tag_name: "ISOUSC"
    name: "Intensité Souscrite"
    unit_of_measurement: "A"
    icon: mdi:current-ac

# --- Capteurs Texte ---
text_sensor:
  - platform: teleinfo
    tag_name: "ADCO"
    name: "Adresse Compteur"
    icon: mdi:identifier

  - platform: teleinfo
    tag_name: "OPTARIF"
    name: "Option Tarifaire"
    icon: mdi:file-document-outline

  - platform: teleinfo
    tag_name: "PTEC"
    name: "Période Tarifaire En Cours"
    icon: mdi:clock-outline

  - platform: teleinfo
    tag_name: "HHPHC"
    name: "Horaire HP HC"
    icon: mdi:clock-check-outline

  - platform: teleinfo
    tag_name: "MOTDETAT"
    name: "Mot d'état"
    icon: mdi:information-outline

# ==========================================
#  BOUTON DE RESET WI-FI SUR GPIO0
# ==========================================

binary_sensor:
  - platform: gpio
    pin:
      number: GPIO0
      mode:
        input: true
        pullup: false
      inverted: false
    name: "Bouton Reset Wifi"
    internal: true
    on_press:
      then:
        - lambda: |-
            esphome::wifi::global_wifi_component->save_wifi_sta("", "");
        - button.press: reboot_button

button:
  - platform: restart
    id: reboot_button
    name: "Redémarrer"
    internal: true

# ==========================================
#  LED INTERNE SUR GPIO2 (CLIGNOTANTE DYNAMIQUE)
# ==========================================

output:
  - platform: gpio
    pin: GPIO2
    id: led_gpio2

switch:
  - platform: output
    output: led_gpio2
    id: led_bleue
    internal: true

interval:
  - id: clignotement_interval
    interval: 250ms # Démarre en clignotement rapide
    then:
      - switch.toggle: led_bleue
```

<div id='Update'/> 

Ce fichier YAML reflète le fonctionnel actuel du Module TIC et permet:
* De lire les données TIC du compteur Linky,
* D'effectuer le clignotement de la LED Status,
* D'effectuer un Reset sur l'appuis du bouton Reset.

## Mise à jour du Module TIC

La mise à jour du Module TIC peut être effectuer avec [l'utilitaire OTA_Updater.exe](https://github.com/bastoon577-lang/OTA_Updater).
<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/bffdc1ac-714e-4903-89a8-02d2d4185db6"/>
  </picture>
</div>

Le données issues du Module TIC seront alors disponibles dans l'interface de Home Assistant :

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/e83504f6-8d16-4796-8863-a0f3246de886"/>
  </picture>
</div>


#### Auteur : *Sébastien DALIGAULT*. 