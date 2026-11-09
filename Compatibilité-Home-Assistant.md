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
* D'injecter l'un des [fichiers YAML](https://github.com/bastoon577-lang/Module_TIC/tree/main/HOME_ASSISTANT#configurations) en fonction du mode utilisé,
* De modifier vos SSID/Clé Wifi,
* De récupérer votre clé API,
* De cliquer sur "Télécharger le binaire du firmware",
* De télécharger le firmware.

> ⚠️ Modifier vos SSID et clé WIFI avec les informations liées à votre point d'accès (BOX, routeur, etc.) :
> ```
> wifi:
>   ssid: !secret wifi_ssid
>   password: !secret wifi_password
> ```

> ⚠️ Prendre la clé API fournie à la création de l'équipement:
> ```
> api:
>      encryption:
>        key: "v5osKlnEuPECpmbMberIlnRmkW9O+vbxpt0vTiOsX8k="
> ```


<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/3421fe4a-048d-44af-b646-c666425dc243"/>
  </picture>
</div>

Ces fichiers YAML reflètent le fonctionnel actuel du Module TIC et permet:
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