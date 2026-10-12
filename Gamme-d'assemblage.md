
## Liste du matériel

| Composant | Quantité | Emplacement | ATTENTION PARTICULIÈRE |
| :--- | :---: | :---: | :---: |
| **Convertisseur AC/DC** | 1 | U2 | |
| **Fusible** | 1 | F1 | |
| **Optocoupleur** | 1 | U1 | ⚠️ |
| **Bornier 2 points** | 1 | TIC | |
| **Bornier 2 points** | 1 | POWER | |
| **Bouton poussoir** | 1 | RESET | |
| **Connecteur femelle 2x4** | 1 | J1 | |
| **Résistance 10K** | 1 | R2 | ⚠️ |
| **Résistance 4K7** | 1 | R1 | ⚠️ |
| **MOSFET BS170 ou 2N7000** | 1 | Q1 | ⚠️ |
| **ESP01** | 1 | Dans le connecteur J1 | |
| **Boitier plastique** | 1 | | |
| **Guide lumineux** | 1 | | |
| **Vis** | 2 | | |
| **Etiquette Module TIC** | 1 | | |

## Assemblage du PCB

Intégrer l'ensemble des composants sur la partie supérieure du PCB ModuleTIC (côté sérigraphie), puis connecter l'ESP01 sur le connecteur femelle 2x4.

> ⚠️ **L'optocoupleur** possède un sens de montage qu'il est nécessaire de respecter, par conséquent, positionner la mire de celui-ci sur la mire sérigraphiée (_point sur le composant vers le point sérigraphié_).

> ⚠️ **La résistance R3** n'est pas a monter (_En prévision d'un tirage Pullup sur l'entrée UART_).

> ⚠️ **Choix des résistances**, ne pas se tromper sur l'intégration des résistances R1 et R2 (_Elles ne possèdent pas les mêmes valeurs_).

> ⚠️ **Le MOSFET Q1** doit être monté :
>  * **2N7000**, selon la sérigraphie,
>  * **BS170**, à l'envers de la sérigraphie (**Photo ci-dessous**).
> 
> Les 2 composants ne sont pas pin compatible, il est nécessaire de lire la référence au dos du composant.

<picture>
   <img src="https://github.com/user-attachments/assets/b8256b88-6af4-4771-9d37-7bc43e575cb0" alt="ModuleTIC without AC/DC"/>
</picture>

## Assemblage du boitier

Déposer [l’étiquette autocollante "Module TIC"](https://github.com/bastoon577-lang/Module_TIC/tree/main/HARDWARE/PLASTURGIE) sur la face avant du boitier, puis, percer la boite aux emplacements :
* Status LED,
* Reset.

Positionner le guide lumineux au travers du trou "Status LED".

Puis intégrer le Module TIC à l'aide des vis dans le fond de la boite.

<picture>
   <img src="https://github.com/user-attachments/assets/f6c3b767-9e89-4c3f-935c-964590e60090" alt="Boitier"/>
</picture>

## Configuration et utilisation du Module TIC

Enfin, veuillez vous référer au Wiki [Configuration et utilisation du Module TIC](https://github.com/bastoon577-lang/Module_TIC/wiki/Configuration-et-utilisation-du-Module-TIC) ou consulter [la notice d'utilisation](https://github.com/bastoon577-lang/Module_TIC/blob/main/USER_MANUAL/Notice%20Module%20TIC.pdf).

###### Auteur : *Sébastien DALIGAULT*. 