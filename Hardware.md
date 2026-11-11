## Module-TIC

Intégré dans un boitier pouvant être acheté sur [Amazon](https://www.amazon.fr/dp/B07NP1SBT9?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_3) où [AliExpress](https://fr.aliexpress.com/item/1005008979303015.html) pouvant être intégré sur rail DIN dans un tableau électrique :

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/b665a905-9382-4bed-ac27-a94a206bf244" alt="ModuleTIC"/>
  </picture>
</div>

Le Module TIC est munie de 2 borniers 2 points permettant un raccordement :
 1. Sur une source 230Vac.
 2. Sur le bornier TIC du compteur Linky.

## PCB

L'électronique est très simple, voici le synopsis:

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/c6846a4d-0634-4c4e-9d1e-6d6ad3f0b3e5" alt="ModuleTIC"/>
  </picture>
</div>

Il intègre:
 1. Un bornier d'alimentation 230Vac,
 2. Un bornier de données TIC (relié sur les bornes I1 et I2 du compteur Linky),
 3. Une alimentation AC/DC (230Vac/3V3) (CFM06S033-E) ou (AM21-3W033),
 4. Une protection par fusible réarmable,
 5. Un optocoupleur (SCH620A) ou (LTV814),
 6. Un MOSFET (2N7000) ou (BS170),
 7. Une résistance Pulldown 10K,
 8. Un résistance suiveuse 4K7,
 6. Un bouton poussoir (permettant un RESET),
 7. Un emplacement pour l'ESP01.

<div align="center">
  <picture>
    <img src="https://github.com/user-attachments/assets/562c3ef9-c3d5-4861-aaba-9bbc231559af" alt="Schéma"/>
  </picture>
</div>

J'ai mis à disposition les sources complètes (BOM, GERBER, etc.) pour la reproduction du PCB ModuleTIC [ici](https://oshwlab.com/sebastiendaligault577/module-tic) que j'ai fait imprimé chez [JLCPCB](https://jlcpcb.com/fr/?from=t1_france&gad_source=1&gad_campaignid=22816912221&gclid=CjwKCAjwxb7RBhA5EiwAQ-AAdAA14H3HSPcA5iJi0b9ELBZxiE4g4ar-gzyYgUTeqq2lm2xu-K8XbBoCG00QAvD_BwE).

J'ai du matériel à disposition [ici](https://github.com/bastoon577-lang/Module_TIC/wiki/Fourniture-Hardware) 😉

#### Auteur : *Sébastien DALIGAULT*. 