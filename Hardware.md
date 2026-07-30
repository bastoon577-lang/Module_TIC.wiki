## Module-TIC

Intégré dans un boitier pouvant être acheté sur [Amazon](https://www.amazon.fr/dp/B07NP1SBT9?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_3) où [AliExpress](https://fr.aliexpress.com/item/1005008979303015.html).

<div align="center">
  <picture>
    <source media="(min-width: 300px)" srcset="https://github.com/user-attachments/assets/b665a905-9382-4bed-ac27-a94a206bf244" />
    <source media="(min-width: 350px)" srcset="https://github.com/user-attachments/assets/b665a905-9382-4bed-ac27-a94a206bf244" />
    <img src="https://github.com/user-attachments/assets/b665a905-9382-4bed-ac27-a94a206bf244" alt="ModuleTIC"/>
  </picture>
</div>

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