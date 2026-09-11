<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/9b374b63-7f9b-422f-924e-f8ca3a1aae5c"/>
  </picture>
</div>

**Le Module TIC peut être rendu compatible pour fonctionner avec l'environnement [Home Assistant](https://www.home-assistant.io/)**, un logiciel gratuit et open-source qui centralise et automatise tous les appareils connectés de la maison sur une seule interface.

> ⚠️ Je pars du principe qu'une installation **Home Assistant est déjà déployée sur votre installation** et que **vous n'êtes pas en mesure de [flasher l'ESP01](https://github.com/bastoon577-lang/Module_TIC/wiki/Software#flasher-lesp01)** pour effectuer la migration vers la compatibilité Home Assistant.
Je vous donne donc ici les moyens d'effectuer la migration sans avoir à flasher l'ESP01.

*******
Table des matières
 1. [Installer le Module TIC sur votre réseau](https://github.com/bastoon577-lang/Module_TIC/wiki/Compatibilit%C3%A9-Home-Assistant#installer-le-module-tic-sur-votre-r%C3%A9seau) 
 2. [Installation de ESPHome](https://github.com/bastoon577-lang/Module_TIC/wiki/Compatibilit%C3%A9-Home-Assistant#installation-de-esphome)
 3. [Génération du firmware](https://github.com/bastoon577-lang/Module_TIC/wiki/Compatibilit%C3%A9-Home-Assistant#g%C3%A9n%C3%A9ration-du-firmware)
 4. [Migration vers le firmware Home Assistant par OTA](https://github.com/bastoon577-lang/Module_TIC/wiki/Compatibilit%C3%A9-Home-Assistant#migration-vers-le-firmware-home-assistant-par-ota)
 5. [Re-migration vers un Module TIC_vx-xx-xx par OTA](https://github.com/bastoon577-lang/Module_TIC/wiki/Compatibilit%C3%A9-Home-Assistant#re-migration-vers-un-module-tic_vx-xx-xx-par-ota)
*******

## Installer le Module TIC sur votre réseau

Effectuez le déploiement du Module TIC sur votre réseau en suivant la procédure de [Configuration-et-utilisation-du-Module-TIC](https://github.com/bastoon577-lang/Module_TIC/wiki/Configuration-et-utilisation-du-Module-TIC#configuration-du-module-tic).
Celui-ci doit être accessible sur le réseau et vous permettre de consulter les données issues du compteur Linky.

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/760f074a-3b25-49a7-9fab-c1d0f2d6595d"/>
  </picture>
</div>

## Installation de ESPHome

Dans l'interface de Home Assistant, installez l'application **ESPHome**:
<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/ab4bef05-8cfb-4c42-b610-eaa2d195fa32"/>
  </picture>
</div>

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
  name: smartcharger
  friendly_name: smartcharger

esp8266:
  board: esp01_1m

logger:
  baud_rate: 0 # Désactive les logs sur le port série (utilisé par le RS485)

api:
  encryption:
    key: !secret smartcharger__encryption_key

ota:
  - platform: esphome

# ==========================================
#  SERVEUR WEB EMBARQUÉ
# ==========================================

web_server:
  port: 80

captive_portal:

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  ap:
    ssid: SmartCharger
    password: SmartCharger

# --- 1. COMMUNICATION UART / MODBUS ---
uart:
  - id: uart_modbus
    tx_pin: GPIO1
    rx_pin: GPIO3
    baud_rate: 9600

modbus:
  id: modbus_bus
  uart_id: uart_modbus

modbus_controller:
  - id: borne_charge
    address: 0x01
    modbus_id: modbus_bus
    update_interval: 2s

globals:
  - id: consigne_ampere
    type: int
    restore_value: true
    initial_value: '6'
  - id: borne_est_verrouillee
    type: bool
    restore_value: true
    initial_value: 'false'
  - id: derniere_maj_tic
    type: uint32_t
    restore_value: false
    initial_value: '0'

# --- 2. CONTRÔLES ---
number:
  # Registre Modbus 109 : Écriture brute via l'équation ((x * 1000) / 6)
  - platform: modbus_controller
    modbus_controller_id: borne_charge
    name: "Courant de charge VE"
    id: consigne_modbus
    icon: "mdi:ev-station"
    register_type: holding
    address: 109
    value_type: U_WORD
    min_value: 6
    max_value: 32
    step: 1
    lambda: |-
      int a = (int)std::round(x * 6.0f / 1000.0f);
      id(consigne_ampere) = a;
      return (float)a;
    write_lambda: |-
      id(consigne_ampere) = (int)std::round(x);
      return std::round(x * 1000.0f / 6.0f);

  # Registre Modbus 141 : Commandes de déblocage (1) / blocage (2)
  - platform: modbus_controller
    modbus_controller_id: borne_charge
    name: "Commande verrouillage borne"
    id: commande_verrou_modbus
    internal: true
    register_type: holding
    address: 141
    value_type: U_WORD

  # Curseur : Courant limite de charge (Cible MAX)
  - platform: template
    name: "Courant limite de charge"
    id: courant_limite
    unit_of_measurement: "A"
    min_value: 6
    max_value: 32
    step: 1
    initial_value: 32
    optimistic: true
    restore_value: true

  # Curseur : Courant dégradé (Consigne minimale / secours)
  - platform: template
    name: "Courant dégradé"
    id: courant_degrade
    unit_of_measurement: "A"
    min_value: 6
    max_value: 32
    step: 1
    initial_value: 6
    optimistic: true
    restore_value: true

switch:
  - platform: template
    name: "Heure creuse uniquement"
    id: hc_uniquement
    optimistic: true
    restore_mode: RESTORE_DEFAULT_OFF

# --- 3. CAPTEURS TIC (HA) & BORNE ---
text_sensor:
  - platform: homeassistant
    entity_id: sensor.moduletic_ptec
    id: tic_ptec
    internal: true

  - platform: template
    name: "Statut de la borne"
    id: statut_borne_texte
    icon: "mdi:ev-station"
    lambda: |-
      if (std::isnan(id(etat_borne).state)) {
        return std::string("Indisponible");
      }
      if (id(borne_est_verrouillee)) {
        return std::string("Bloqué");
      }
      int etat = (int) id(etat_borne).state;
      switch (etat) {
        case 1: return std::string("VE déconnecté");
        case 3: 
        case 4: return std::string("VE connecté");
        case 5: return std::string("VE en charge");
        default: return std::string("Défaut");
      }

sensor:
  - platform: homeassistant
    entity_id: sensor.moduletic_iinst
    id: tic_iinst
    internal: true

  - platform: homeassistant
    entity_id: sensor.moduletic_isousc
    id: tic_isousc
    internal: true

  - platform: homeassistant
    entity_id: sensor.moduletic_hchp
    id: tic_hchp
    internal: true
    on_value:
      then:
        - lambda: |-
            id(derniere_maj_tic) = millis();

  - platform: homeassistant
    entity_id: sensor.moduletic_hchc
    id: tic_hchc
    internal: true
    on_value:
      then:
        - lambda: |-
            id(derniere_maj_tic) = millis();

  - platform: modbus_controller
    modbus_controller_id: borne_charge
    id: etat_borne
    internal: true
    register_type: holding
    address: 141
    value_type: U_WORD
    on_value:
      then:
        # Met à jour le text_sensor en réexécutant sa lambda (évite toute duplication)
        - component.update: statut_borne_texte
        - lambda: |-
            static int ancien_etat = -1;
            int nouvel_etat = (int) x;

            if (nouvel_etat == 5 && ancien_etat != 5) {
              id(consigne_ampere) = 6;
              id(consigne_modbus).make_call().set_value(6.0f).perform();
            } else if (nouvel_etat != 5 && ancien_etat == 5) {
              id(consigne_ampere) = 6;
              id(consigne_modbus).make_call().set_value(6.0f).perform();
            } else if (nouvel_etat != 5 && id(consigne_ampere) < 6) {
              id(consigne_ampere) = 6;
              id(consigne_modbus).make_call().set_value(6.0f).perform();
            }

            ancien_etat = nouvel_etat;

# --- 4. RÉGULATION ET DÉLESTAGE DYNAMIQUE ---
interval:
  - interval: 5s
    then:
      - script.execute: boucle_rampe_charge

script:
  - id: boucle_rampe_charge
    mode: single
    then:
      - lambda: |-
          // 1. Analyse Heures Creuses / Heures Pleines et Verrouillage
          bool switch_hc = id(hc_uniquement).state;
          std::string periode = id(tic_ptec).state;
          bool is_hc = (periode.find("HC") != std::string::npos);

          if (switch_hc && !is_hc) {
            if (!id(borne_est_verrouillee)) {
              id(commande_verrou_modbus).make_call().set_value(2).perform();
              id(borne_est_verrouillee) = true;
              id(statut_borne_texte).publish_state("Bloqué");
            }
            if (id(consigne_ampere) != 6) {
              id(consigne_ampere) = 6;
              id(consigne_modbus).make_call().set_value(6.0f).perform();
            }
            return;
          } else {
            if (id(borne_est_verrouillee)) {
              id(commande_verrou_modbus).make_call().set_value(1).perform();
              id(borne_est_verrouillee) = false;

              if ((int)id(etat_borne).state == 5 || (int)id(etat_borne).state == 4) {
                id(consigne_ampere) = 6;
                id(consigne_modbus).make_call().set_value(6.0f).perform();
              }
            }
          }

          // 2. Traitement uniquement si la borne est en charge (Statut 5)
          int statut = (int)id(etat_borne).state;
          if (statut != 5) {
            if (id(consigne_ampere) != 6) {
              id(consigne_ampere) = 6;
              id(consigne_modbus).make_call().set_value(6.0f).perform();
            }
            return;
          }

          // 3. Récupération des données TIC
          float iinst = id(tic_iinst).state;
          float isousc = id(tic_isousc).state;

          // VÉRIFICATION DÉFAUT TIC (Valeurs non numériques OU absentes depuis + de 30s)
          bool tic_invalide = std::isnan(iinst) || std::isnan(isousc) || isousc == 0;
          bool tic_timeout = (id(derniere_maj_tic) == 0) || ((millis() - id(derniere_maj_tic)) > 30000);

          int val_courant_degrade = (int)id(courant_degrade).state;
          if (val_courant_degrade < 6) val_courant_degrade = 6;

          if (tic_invalide || tic_timeout) {
            if (id(consigne_ampere) != val_courant_degrade) {
              id(consigne_ampere) = val_courant_degrade;
              id(consigne_modbus).make_call().set_value((float)val_courant_degrade).perform();
            }
            return;
          }

          // --- SÉCURITÉ URGENCE STRICTE : SURCHARGE SEUIL HAUT (IINST >= ISOUSC + 5A) ---
          if (iinst >= (isousc + 5.0f)) {
            if (id(consigne_ampere) != 6) {
              id(consigne_ampere) = 6;
              id(consigne_modbus).make_call().set_value(6.0f).perform();
            }
            return;
          }

          const int MINIMAL_CHARGE_CURRENT = 6;
          const int MAXIMAL_CHARGE_CURRENT = 32;
          const float BIG_GAP_GRID_CURRENT = 3.0f;
          const float NULL_GAP_GRID_CURRENT = 0.0f;

          float available_current = isousc - iinst;
          int current_charge = id(consigne_ampere);

          if (current_charge < 6) {
            current_charge = 6;
          }

          // --- ASSERVISSEMENT DE LA MONTEE / DESCENTE ---
          if (available_current < -BIG_GAP_GRID_CURRENT) {
            current_charge = MINIMAL_CHARGE_CURRENT;
          } 
          else if (available_current < NULL_GAP_GRID_CURRENT) {
            if (current_charge > MINIMAL_CHARGE_CURRENT) {
              current_charge -= 1;
            }
          } 
          else if (available_current == NULL_GAP_GRID_CURRENT) {
            // Ne rien faire
          } 
          else if (available_current < BIG_GAP_GRID_CURRENT) {
            if (current_charge < MAXIMAL_CHARGE_CURRENT) {
              current_charge += 1;
            }
          } 
          else {
            if (current_charge < MAXIMAL_CHARGE_CURRENT) {
              current_charge += 2;
            }
          }

          // --- LIMITATIONS ET APLATS (GARANTIE STRICTE [6A - LIMITE]) ---
          int limite_user = (int)id(courant_limite).state;
          if (current_charge > limite_user) current_charge = limite_user;
          if (current_charge > (int)isousc) current_charge = (int)isousc;
          if (current_charge > MAXIMAL_CHARGE_CURRENT) current_charge = MAXIMAL_CHARGE_CURRENT;
          if (current_charge < MINIMAL_CHARGE_CURRENT) current_charge = MINIMAL_CHARGE_CURRENT;

          // Envoi de la consigne si elle varie
          if (current_charge != id(consigne_ampere)) {
            id(consigne_ampere) = current_charge;
            id(consigne_modbus).make_call().set_value((float)current_charge).perform();
          }
```

Ce fichier YAML reflète le fonctionnel actuel du Module TIC et permet:
* De lire les données TIC du compteur Linky,
* D'envoyer les données sur le serveur Home Assistant
* D'ouvrir un serveur Web permettant de visualiser les données sur le Module TIC
* D'effectuer le clignotement de la LED Status,
* D'effectuer un Reset sur l'appuis du bouton Reset.

## Migration vers le firmware Home Assistant par OTA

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

## Re-migration vers un Module TIC_vx-xx-xx par OTA

Le retour vers le firmware d'origine ModuleTIC_vX-XX-XX est possible en utilisant l'interface Web du Module TIC Home assistant.
Pour se faire :
* Rendez-vous dans les [Releases Module TIC](https://github.com/bastoon577-lang/Module_TIC/releases)
* Téléchargez le binaire Module_TIC_vX-XX-XX.bin
* Mettre à jour le Module TIC au travers de son interface Web.

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/0f875ec3-18a0-47de-946e-e775776f7b88"/>
  </picture>
</div>


#### Auteur : *Sébastien DALIGAULT*. 