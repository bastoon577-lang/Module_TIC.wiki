*******
Table des matières
 1. [Configuration du Module TIC](https://github.com/bastoon577-lang/Module_TIC/wiki/Configuration-et-utilisation-du-Module-TIC#configuration-du-module-tic)
 2. [Utilisation du Module TIC](https://github.com/bastoon577-lang/Module_TIC/wiki/Configuration-et-utilisation-du-Module-TIC#utilisation-du-module-tic)
 3. [Retour en configuration par défaut](https://github.com/bastoon577-lang/Module_TIC/wiki/Configuration-et-utilisation-du-Module-TIC#retour-en-configuration-par-d%C3%A9faut)
*******

La LED intégrée de l'ESP01 reflète l'état de configuration du Module TIC :
* Clignotement rapide indique que l'équipement n'est pas configuré.
* Clignotement lent indique que l'équipement est configuré.


## Configuration du Module TIC
Il est tout d'abord nécessaire de :
 1. Se connecter au hotspot Wifi <b>ModuleTIC</b> avec le mot de passe <b>ModuleTIC</b>.
 2. Ouvrir un navigateur Web en utilisant l'url <b>192.168.4.1:80</b>.
 3. Effectuer la configuration pas à pas.

En fonction du [contexte réseau que vous souhaitez adopter](https://github.com/bastoon577-lang/Module_TIC/wiki#utilisation-g%C3%A9n%C3%A9rale-du-module-tic), effectuer la configuration pas à pas exposée par l'application WEB du Module TIC.

<div align="center">
  <picture>
    <source media="(min-width: 768px)" srcset="https://github.com/user-attachments/assets/ab2be39c-43ed-4d27-b17a-17238485e17c" />
    <source media="(min-width: 500px)" srcset="https://github.com/user-attachments/assets/ab2be39c-43ed-4d27-b17a-17238485e17c" />
    <img src="https://github.com/user-attachments/assets/ab2be39c-43ed-4d27-b17a-17238485e17c" alt="ModuleTIC"/>
  </picture>
</div>

## Utilisation du Module TIC
Le Module TIC est maintenant prêt à être utilisé; vous pouvez:
 1. Consulter les données TIC au travers de l'interface WEB offert par le Module TIC.
 2. Consulter les données TIC au travers d'un service [WebSockets Client](https://github.com/bastoon577-lang/websocket-client).

https://github.com/user-attachments/assets/91f561cf-4364-4eaf-bc3b-9f14595d41f4

## Retour en configuration par défaut

Un retour en configuration par défaut est possible à tout moment, par:
* Un appuis long sur le bouton physique **RESET** de l'équipement.
* Un appuis sur le bouton **Retour usine** de l'interface WEB.

#### Auteur : *Sébastien DALIGAULT*. 