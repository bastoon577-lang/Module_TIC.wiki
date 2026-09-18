
## Liste du matériel

| Composant | Quantité |
| :--- | :---: |
| **Convertisseur AC/DC** | 1 |
| **Fusible** | 1 |
| **Optocoupleur** | 1 |
| **Bornier 2 points** | 2 |
| **Bouton poussoir** | 1 |
| **Connecteur femelle 2x4** | 1 |
| **Résistance 1K** | 2 |
| **ESP01** | 1 |
| **Boitier plastique** | 1 |
| **Guide lumineux** | 1 |
| **Vis** | 2 |
| **Etiquette Module TIC** | 1 |

## Assemblage du PCB

Intégrer l'ensemble des composants sur la partie supérieure du PCB ModuleTIC (côté sérigraphie), puis connecter l'ESP01 sur le connecteur femelle 2x4.

> ⚠️ **L'optocoupleur** possède un sens de montage qu'il est nécessaire de respecter. Positionner la mire de celui-ci en haut à gauche (côté convertisseur AC/DC) comme présenté dans l'image ci-dessous :

<picture>
   <img src="https://github.com/user-attachments/assets/f0e94a98-0f83-4548-927b-2211d8b8f467" alt="ModuleTIC without AC/DC"/>
</picture>

Puis, intégrer le convertisseur AC/DC et l'ESP01 :

<picture>
   <img src="https://github.com/user-attachments/assets/fcf531c7-c2bf-4a0b-b361-bac1d4dd5002" alt="ModuleTIC with AC/DC"/>
</picture>

> ⚠️ **Un BUG hardware est présent sur le PCB Module TIC v2**; il est nécessaire de positionner une résistance de 1K en pullup sur le signal UART de l'ESP01 !!!

<picture>
   <img src="https://github.com/user-attachments/assets/13234d91-f0e6-4112-ab58-dba483e32d72"/>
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