# Module_TIC
Le Module TIC est un équipement fonctionnant sur plateforme [ESP01](https://www.captain-arduino.fr/esp8266-01s/) capable d'extraire les données issues du bornier TIC du compteur Linky et de les partager/offrir sur un réseau TCP/IP au travers du WIFI et d'un mécanisme WebSocket.

<div align="center">
  <picture>
    <source media="(min-width: 768px)" srcset="https://github.com/user-attachments/assets/b665a905-9382-4bed-ac27-a94a206bf244" />
    <source media="(min-width: 500px)" srcset="https://github.com/user-attachments/assets/b665a905-9382-4bed-ac27-a94a206bf244" />
    <img src="https://github.com/user-attachments/assets/b665a905-9382-4bed-ac27-a94a206bf244" alt="ModuleTIC"/>
  </picture>
</div>

*******
Table des matières
 1. [Qu'est-ce que le bornier TIC Linky ?](https://github.com/bastoon577-lang/Module_TIC/wiki#quest-ce-que-le-bornier-tic-linky-)
 2. [Comment fonctionne le Module TIC ?](https://github.com/bastoon577-lang/Module_TIC/wiki#comment-fonctionne-le-module-tic-)
 3. [Utilisation générale du Module TIC](https://github.com/bastoon577-lang/Module_TIC/wiki#utilisation-g%C3%A9n%C3%A9rale-du-module-tic)
 4. [Configuration et utilisation du Module TIC](https://github.com/bastoon577-lang/Module_TIC/wiki#configuration-et-utilisation-du-module-tic)
*******

## Qu'est-ce que le bornier TIC Linky ?
Le bornier TIC pour Télé-Information Client, tels que les compteurs Linky, sont des dispositifs installés par les fournisseurs d'énergie pour mesurer et enregistrer la consommation électrique des bâtiments intelligents. Les bornes du bornier TIC permettent le raccordement d'un conducteur de diamètre compris entre 0,4 et 1,4 mm (section de 0,12 à 1,5 mm²) pour une tension de sortie en TBT limité à 130 mW auto-alimenté sur la borne A. Les données transitent quant à elles sur les bornes I2 et I2 suivant le protocole décrit [ici](https://github.com/JordanMartin/linky-teleinfo/blob/master/linky-tic-specs.pdf).

`TOUT SIMPLEMENT : CE BORNIER PERMET DE VISUALISER LES DONNÉES DE CONSOMMATION LIÉES AU COMPTEUR LES DIFFUSANT.`

## Comment fonctionne le Module TIC ?
Le Module TIC est construit autour d'un ESP01 munie d'un [ESP-8266](https://fr.wikipedia.org/wiki/ESP8266), et permet:
 * D'offrir une interface WEB permettant l'observation des données TIC en temps réel.
 * D'offrir les données TIC à tous types d'équipements souhaitant les exploiter au travers d'un mécanisme WebSocket.

Pour fonctionner, le Module TIC doit être un équipement complet regroupant:
 * Une partie [software](https://github.com/bastoon577-lang/Module_TIC/wiki/Software).
 * Une partie [hardware](https://github.com/bastoon577-lang/Module_TIC/wiki/Hardware).

Conçu pour une intégration sur rail DIN dans le tableau électrique de l'habitat, le Module TIC doit être connecté au bornier TIC du compteur Linky et à une source d'alimentation 230Vac.

<div align="center">
  <picture>
    <source media="(min-width: 768px)" srcset="https://github.com/user-attachments/assets/45fe7666-8c64-4c39-b018-55b545891785" />
    <source media="(min-width: 500px)" srcset="https://github.com/user-attachments/assets/45fe7666-8c64-4c39-b018-55b545891785" />
    <img src="https://github.com/user-attachments/assets/45fe7666-8c64-4c39-b018-55b545891785" alt="ModuleTIC"/>
  </picture>
</div>

## Utilisation générale du Module TIC
Le Module TIC possède 2 modes de fonctionnements sur le réseau WIFI :
 1. Mode sur réseau.
 2. Mode autonome.

<div align="center">
  <picture>
    <source media="(min-width: 768px)" srcset="https://github.com/user-attachments/assets/ddb9c2d5-41ed-4786-b467-dac1ae6702d6" />
    <source media="(min-width: 500px)" srcset="https://github.com/user-attachments/assets/ddb9c2d5-41ed-4786-b467-dac1ae6702d6" />
    <img src="https://github.com/user-attachments/assets/ddb9c2d5-41ed-4786-b467-dac1ae6702d6" alt="ModuleTIC"/>
  </picture>
</div>

Le _mode sur réseau_ permet la connexion du Module TIC sur un réseau LAN existant au travers d'un hotspot Wifi tandis que le _mode autonome_ permet la création d'un hotspot Wifi via le Module TIC.

Dans tous les cas, le Module permet d'accéder aux données issues du compteur électrique Linky au travers d'un terminal (mobile, PC, tablette), mais aussi et surtout, au travers d'un mécanisme [WebSocket](https://en.wikipedia.org/wiki/WebSocket#:~:text=The%20WebSocket%20protocol%20enables%20full,from%20and%20to%20the%20server.) client, dont vous trouverez un Script permettant la lecture en Python [ici](https://github.com/bastoon577-lang/websocket-client?tab=readme-ov-file).

## Configuration et utilisation du Module TIC

Veuillez vous référer au Wiki [Configuration et utilisation du Module TIC](https://github.com/bastoon577-lang/Module_TIC/wiki/Configuration-et-utilisation-du-Module-TIC) ou consulter [la notice d'utilisation](https://github.com/bastoon577-lang/Module_TIC/blob/main/USER_MANUAL/Notice%20Module%20TIC.pdf).

 
#### Auteur : *Sébastien DALIGAULT*. 
