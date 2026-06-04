## Module-TIC

Intégré dans un boitier :
 1. Pouvant être acheté sur [Amazon](https://www.amazon.fr/dp/B07NP1SBT9?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_3) où [AliExpress](https://fr.aliexpress.com/item/1005008979303015.html) .
 2. Pouvant être [imprimé en 3D](https://github.com/bastoon577-lang/Module_TIC/tree/main/HARDWARE/PLASTURGIE).

<div align="center"><img width="945" height="481" alt="hardware" src="https://github.com/user-attachments/assets/78d5c92e-c0d7-4bc9-a492-553c85b45a63" /></div>


Le Module TIC est munie de 2 borniers 2 points permettant un raccordement :
 1. Sur une source 230Vac.
 2. Sur le bornier TIC du compteur Linky.

## PCB

L'électronique est très simple, voici le synopsis:

<div align="center"><img width="358" height="138" alt="Synopsis" src="https://github.com/user-attachments/assets/c6846a4d-0634-4c4e-9d1e-6d6ad3f0b3e5" /></div>

Il intègre:
 1. Un bornier d'alimentation 230Vac,
 2. Un bornier de données TIC (relié sur les bornes I1 et I2 du compteur Linky),
 3. Une alimentation AC/DC (230Vac/3V3) (CFM06S033-E) ou (AM21-3W033),
 4. Une protection par fusible réarmable (pouvant être shuntée par jumper sur H1),
 5. Un optocoupleur (SCH620A),
 6. Un bouton poussoir (permettant un RESET),
 7. Un emplacement pour l'ESP01.

Le schéma de câblage est disponible [ici](https://github.com/bastoon577-lang/Module_TIC/tree/main/HARDWARE/PCB), ainsi que l'ensemble permettant la mise en production du PCB.

#### Auteur : *Sébastien DALIGAULT*. 