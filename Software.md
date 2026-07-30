## Compilation du Module_TIC
La compilation du code peut être effectuée par l'intermédiaire du logiciel Arduino dont voici les étapes:
 1. Installer [l'IDE Arduino](https://www.arduino.cc/en/software/).
 2. Configurer l'environnement de compilation ESP8266 en utilisant le [tuto suivant](https://fr.macerobotics.com/developpeur/tutoriels/programmer-le-microcontroleur-esp8266-avec-lide-arduino/).
 3. Installer ou télécharger la librairie [WebSockets_Generic](https://github.com/khoih-prog/WebSockets_Generic).
 4. Ouvrir le projet [Module_TIC](https://github.com/bastoon577-lang/Module_TIC/tree/main/SOFTWARE/Module_TIC) via l'IDE Arduino.
 5. Compiler le projet.


<div align="center">
  <picture>
    <source media="(min-width: 652px)" srcset="https://github.com/user-attachments/assets/f1e59d57-ca56-42a4-b17c-885733d5c665" />
    <source media="(min-width: 736px)" srcset="https://github.com/user-attachments/assets/f1e59d57-ca56-42a4-b17c-885733d5c665" />
    <img src="https://github.com/user-attachments/assets/f1e59d57-ca56-42a4-b17c-885733d5c665" alt="ModuleTIC"/>
  </picture>
</div>

## Flasher l'ESP01
Le flashage de l'ESP01 peut être effectué en utilisant un [USB to TTL CH340G Converter Module Adapter](https://www.aliexpress.com/p/tesla-landing/index.html?scenario=c_ppc_item_bridge&productId=1005008919910784&_immersiveMode=true&withMainCard=true&src=google-language&aff_platform=true&isdl=y&src=google&albch=shopping&acnt=248-630-5778&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=UneMJZVf&gclsrc=aw.ds&&albagn=888888&&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en1005008919910784&ds_e_product_merchant_id=5325615152&ds_e_product_country=ZZ&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=23109390367&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gad_campaignid=23099403303&gclid=CjwKCAiAh5XNBhAAEiwA_Bu8FUpUY3RTE0Qu_yL8b9UcH4vhafQ4U0CGQQeXbEh9xW5IKUVfUlVMzhoCgdsQAvD_BwE) modifié, dont la manipulation est expliquée [dans ce tuto](https://www.diyhobi.com/flash-program-esp-01-using-usb-serial-adapter/).

Brancher l'adaptateur munie de l'ESP01, puis téléverser via l'IDE Arduino.

<div align="center">
  <picture>
    <source media="(min-width: 652px)" srcset="https://github.com/user-attachments/assets/473dc032-417a-44c3-8c5a-482ae236f908" />
    <source media="(min-width: 736px)" srcset="https://github.com/user-attachments/assets/473dc032-417a-44c3-8c5a-482ae236f908" />
    <img src="https://github.com/user-attachments/assets/473dc032-417a-44c3-8c5a-482ae236f908" alt="ModuleTIC"/>
  </picture>
</div>

#### Auteur : *Sébastien DALIGAULT*. 
