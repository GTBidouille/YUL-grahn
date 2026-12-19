# Sapin de Noël GTB 2026

> **Une création originale.** Ce n'est pas le montage de l'année… mais il cache bien son 'petit' jeu !

Un sapin de Noël imprimé en 3D, électronique, lumineux, avec un RTC, une lithophanie, des fibres optiques, quelques clins d'oeil et un petit, tout petit challenge à résoudre.

<p>
  <img alt="CH32V003" src="https://img.shields.io/badge/MCU-CH32V003F4P6-2b6cb0?style=flat-square">
  <img alt="RTC" src="https://img.shields.io/badge/RTC-PCF8523T-2f855a?style=flat-square">
  <img alt="Alim" src="https://img.shields.io/badge/Alim-2%C3%97AA%20%2B%20boost%205%C2%A0V-f6ad55?style=flat-square">
  <img alt="PCB" src="https://img.shields.io/badge/PCB-KiCad%2010-805ad5?style=flat-square">
  <img alt="3D" src="https://img.shields.io/badge/3D-Bambu%20Studio-38a169?style=flat-square">
</p>

![Sapin de Noël assemblé](docs/montage/IMG_20261215_092024_828.webp)

> **Dépôt en cours de construction** : Pour l'instant, ce dépôt contient le README ( l'histoire, quelques infos/indices et galère) , les datasheets et les photos. Le PCB, le firmware et les modèles 3D seront ajoutés prochainement.

---

## Sommaire

- [Le concept](#-le-concept)
- [Ce que contient le sapin](#-ce-que-contient-le-sapin)
- [Le PCB en détail](#-le-pcb-en-détail)
- [Quand on l'allume](#-quand-on-lallume)
- [Montage](#-montage)
- [Le challenge](#-le-challenge)
- [Écueils rencontrés](#-écueils-rencontrés)
- [Organisation du dépôt](#-organisation-du-dépôt)
- [Reconstruire et flasher](#-reconstruire-et-flasher)
- [Liens et crédits](#-liens-et-crédits)

---

## Le concept

Le sapin est composé de :

- **un cône imprimé en 3D en deux couleurs** qui représente un sapin sous forme de cône. Il comporte une zone légèrement aplanie pour afficher un message en **lithophanie** ;
- **un petit tube (mât)** qui relie le PCB au sommet du cône, avec un méplat sur le haut du tube et du cône pour bien positionner l'ensemble ;
- **une petite étoile transparente et creuse** qui diffuse la lumière grâce à des **fibres optiques** ;
- **un PCB sur mesure** avec un MCU, un RTC et quelques LEDs.

Le tout tient dans un objet de **~100 mm de haut** (Ø71 mm à la base), alimenté par **2 piles AA**, avec un firmware écrit spécialement pour l'occasion.

---

## Ce que contient le sapin

### Le cône

- Imprimé en **deux couleurs** (vert sapin foncé  + blanc, ou vert sapin clair  selon le modèle). Pas de question de difficulté, juste 2 couleurs differentes.
- **Lithophanie intégrée** : panneau courbe de 54 × 40 mm, image 48 × 34 mm.
- **Guirlande et gouttes incrustées** dans la paroi, sans collage. Cela devait servir à faire ressortir les couleurs.
- **~100 mm de haut**, Ø71 mm à la base, paroi de 1,6 mm.

<img src="docs/montage/lot_cone.webp" alt="Cônes imprimés" width="420">

Détails et fichiers : [`sapin_v5_README.md`](sapin_v5_README.md).

### Le mât

- Base Ø10 mm posée sur le PCB, fût Ø6 ou Ø8 mm, **canal central Ø4 mm**.
- **Trou de lumière Ø5 mm** dans la base : la LED D8 au centre du PCB éclaire le tube et l'étoile.
- **Rainure hélicoïdale** de guidage pour le ruban de LEDs.
- **Collerette et méplat** en haut pour le détrompage avec le cône.
- Plus de vis centrale : le mât tient par le haut dans le sommet du cône.

Détails : [`mast_creux_README.md`](mast_creux_README.md).

### SL'étoile à fibres

- Étoile transparente, **creuse**.
- **24 fibres optiques** regroupées dans un concentrateur au-dessus de la LED D8.
- Les fibres sont **dénudées** puis regroupées avec un peu de gaine thermorétractable.

[`star_fiber_apercu.png`](star_fiber_apercu.png), [`star_fiber_coupe.png`](star_fiber_coupe.png).

---

## Le PCB en détail

Le PCB est un **Ø70 mm, 2 couches, 1,6 mm**, monté avec **3 vis M2**. Tous les composants électroniques sont côté dessus, sauf l'interrupteur, le bouton (quid de ce bouton ? ) , les supports de piles et les pastilles de programmation.

Vous pourrez trouver quelques datasheets dans le repertoire .... datasheets 

| Fonction | Composant / broche | Détails |
|---|---|---|
| **MCU** | CH32V003F4P6 (TSSOP20) | RISC-V RV32EC, 48 MHz, 16 Ko de flash, 2 Ko de RAM |
| **RTC** | PCF8523T + quartz 32,768 kHz | I2C sur PC1/PC2, secours sur pile bouton |
| **Alimentation** | 2×AA en série (3 V) | Boost **MT3608** réglé à 5,1 V  |
| **Rail 3,3 V** | MCP1700-3.3 | Alimente le MCU, le RTC et les pull-ups |
| **LEDs litho** | 4× LED 0805 blanches (D9–D12) | PWM 125 Hz / 32 niveaux |
| **LEDs adressables** | 6× WS2812B | 1× 2×2 mm sur le PCB (D8, l'étoile) + 5× 5×5 mm sur le ruban |
| **Données WS2812** | PA1 |  un **74AHCT1G125** |
| **Bouton** | SW2 sur PC0 | Appui ??? |
| **Interrupteur** | SW1 | Coupure de l'alimentation |
| **UART** | TX = PD0 (TP8), RX = PD1 (TP9) | a quoi ça peut servir??? |
| **Programmation** | TP1 = 3V3, TP2 = GND, TP3 = SWIO, TP4 = NRST | SWIO partage PD1 avec le RX UART |
| **Ruban** | TP5 = VLED, TP6 = DATA, TP7 = GND | Soudure directe du ruban |


### Arbre d'alimentation

- **BT2 + BT3** : deux supports 1×AA **MYOUNG BH-AA-A1AJ020** (LCSC `C5290181`), en série, qui servent aussi de **pieds**.
- **D8** : WS2812B-2020 au centre du PCB, sous le mât ; c'est le premier pixel de la chaîne des LEDs adressables.
- **D9–D12** : 4 LEDs blanches 0805 côté litho, pilotées séparément pour l'allumage progressif.
- **TP1–TP4** : pastilles alignées pour une pince de programmation.
- **TP8/TP9** : pastilles UART dans la même rangée.


Rendus : [rendu dessus](hardware/render_top.png) · [rendu dessous](hardware/render_bottom.png).

<p>
  <img src="hardware/render_top.png" alt="Rendu 3D du PCB, dessus" width="48%">
  <img src="hardware/render_bottom.png" alt="Rendu 3D du PCB, dessous" width="48%">
</p>

Détails et fichiers : [`hardware/README.md`](hardware/README.md).

Debug : [ debug de la WS2812 2×2 à l'analyseur logique](docs/montage/debug_ws2812_20x20.webp) · [liaison série UART](docs/montage/communication_serie.webp).

---

## Quand on l'allume

### Au démarrage

1. **Test de toutes les LEDs** :
   - les **4 LEDs blanches** de litho s'allument et varient en PWM ;
   - les **6 LEDs adressables** s'allument l'une après l'autre : **1 sur le PCB** (2×2 mm) et **5 sur le ruban** (5×5 mm).
2. **Affichage de l'heure** pendant 10 s sur **4 LEDs adressables** (code couleur), avec l'heure lue dans le RTC. Marche moyen :)
3. Puis le sapin entre en veille et attend son prochain réveil.

### Le rythme

- **Toutes les heures**, de **8 h à 20 h**, le sapin s'illumine pendant **30 secondes**.
- Le **24** et le **31 décembre** : Mode réveillon:  **toutes les 5 minutes**, toute la journée.
- Et certains jours, le sapin réserve une petite surprise à quelqu'un enfin pour quelqu'un…
- Hors décembre : quasi éteint, juste un très faible battement toutes les 6 s.

<details>
<summary><strong>Spoilers : calendrier complet de décembre</strong> (cliquez pour ouvrir)</summary>

| Période | Comportement |
|---|---|
| **Avant le 1er décembre** | Très faible battement toutes les 6 s sur une litho et l'étoile |
| **1er → 24 décembre** | Les 4 LEDs de litho se remplissent progressivement ; le mode change chaque jour (respiration, chenillard, scintillement, bougie) |
| **23 et 24 décembre** | La lithophanie est **complètement révélée** |
| **24 décembre** | Lithos à fond, étoile au maximum ; répondre au challenge du jour déclenche le mode fête |
| **25 → 30 décembre** | Les lithos restent allumées mais s'atténuent progressivement |
| **31 décembre** | La luminosité remonte doucement au fil de la journée ; à partir de **18 h**, mode **Saint-Sylvestre** : or(jaune plutot)/blanc, scintillement rapide, lithos en pulsations |

</details>

### Consommation et piles

- Alimentation par **2×AA** (3 V) avec boost 5 V sur le PCB.
- Le firmware utilise le mode **Sleep** du CH32V003 entre deux réveils.
- Une seule illumination par heure (30 s) en dehors des réveillons.
- **Attention** : les LEDs **WS2812B consomment même éteintes** (courant de veille par pixel). Avec 6 pixels, cette consommation permanente domine au repos.
- Autonomie estimée : **pas plus d'environ 2 semaines** avec 2×AA, selon les piles et le nombre de réveils.

---

## Montage

> Toutes les photos sont dans [`docs/montage/`](docs/montage/). Cliquez sur une vignette pour ouvrir la photo en grand.

| Aperçu | Étape |
|---|---|
| <a href="docs/montage/pcb_sur_support_stencil.webp"><img src="docs/montage/thumbs/01_pcb_nu.webp" width="200" alt="PCB nu"></a> | **1. PCB nu** |
| <a href="docs/montage/stencil_avec_pate_placee.webp"><img src="docs/montage/thumbs/02_stencil.webp" width="200" alt="Mise en place du stencil"></a> | **2. Mise en place du stencil** |
| <a href="docs/montage/stencil_avec_pate.webp"><img src="docs/montage/thumbs/03_pate.webp" width="200" alt="Pose de la pâte de soudure"></a> | **3. Pose de la pâte de soudure** |
| <a href="docs/montage/pcb_pate.webp"><img src="docs/montage/thumbs/04_pcb_pate.webp" width="200" alt="PCB avec la pâte"></a> | **4. PCB avec la pâte** · [le lot](docs/montage/pcb_avec_pate.webp) |
| <a href="docs/montage/pcb_soude.webp"><img src="docs/montage/thumbs/05_composants.webp" width="200" alt="Pose des composants"></a> | **5. Pose des composants** |
| <a href="docs/montage/pcb_soude.webp"><img src="docs/montage/thumbs/06_refusion.webp" width="200" alt="Chauffage sur la petite plaque"></a> | **6. Chauffage sur la petite plaque** *(résultat après refusion)* |
| <a href="docs/montage/pcb_monte.webp"><img src="docs/montage/thumbs/07_lot.webp" width="200" alt="Et voilà un lot !"></a> | **7. Et voilà un lot !** |
| <a href="docs/montage/ruban.webp"><img src="docs/montage/thumbs/08_fils_ruban.webp" width="200" alt="Soudure des fils sur les rubans de LEDs"></a> | **8. Soudure des fils sur les rubans de LEDs** |
| <a href="docs/montage/tube_ruban.webp"><img src="docs/montage/thumbs/09_ruban_mat.webp" width="200" alt="Collage du ruban sur le mât intérieur"></a> | **9. Collage du ruban sur le mât intérieur** |
| <a href="docs/montage/fibre.webp"><img src="docs/montage/thumbs/10_fibres.webp" width="200" alt="24 fibres dans le concentrateur"></a> | **10. 24 fibres dans le concentrateur** + un peu de gaine thermorétractable pour les tenir · [guide](docs/montage/fibre_avec_guide_fibre.webp) |
| <a href="docs/montage/fibre_avec_guide_fibre.webp"><img src="docs/montage/thumbs/11_fibres_mat.webp" width="200" alt="Mise en place des fibres dans le mât"></a> | **11. Mise en place des fibres dans le mât**, puis **coupe du haut** pour pouvoir loger l'étoile |
| <a href="docs/montage/montage_mat_pcb.webp"><img src="docs/montage/thumbs/12_mat_pcb.webp" width="200" alt="Collage du mât sur le PCB"></a> | **12. Collage du mât sur le PCB** en respectant le sens (méplat / repère) |
| <a href="docs/montage/montage_mat_pcb.webp"><img src="docs/montage/thumbs/13_soudure_ruban.webp" width="200" alt="Soudure des fils du ruban"></a> | **13. Soudure des fils du ruban** sur les pistes du PCB |
| <a href="docs/montage/IMG_20261215_001206_673.webp"><img src="docs/montage/thumbs/14_cone_pcb.webp" width="200" alt="Mise en place du cône"></a> | **14. Mise en place du cône** sur le PCB, plat du mât en face du plat du cône |
| <a href="hardware/render_bottom.png"><img src="docs/montage/thumbs/15_vis.webp" width="200" alt="3 vis M2 par le dessous"></a> | **15. 3 vis M2** par le dessous *(rendu du dessous)* |
| <a href="docs/montage/IMG_20261215_092024_828.webp"><img src="docs/montage/thumbs/16_etoile.webp" width="200" alt="Étoile"></a> | **16. Étoile** : passer les fibres dans le tube dédié, un peu de colle chaude |

> Astuce : le ruban se soude sur **TP5–TP7** (VLED / DATA / GND).

### Galerie

<p>
  <img src="docs/montage/lot_cone.webp" alt="Cônes imprimés" width="48%">
  <img src="docs/montage/IMG_20261215_001206_673.webp" alt="Lot de sapins montés" width="48%">
</p>
<p>
  <img src="docs/montage/IMG_20261215_092024_828.webp" alt="Sapin terminé" width="48%">
  <img src="docs/montage/montage_mat_pcb.webp" alt="Mâts montés sur les PCB" width="48%">
</p>
<p>
  <img src="docs/montage/debug_ws2812_20x20.webp" alt="Debug de la WS2812 2×2" width="48%">
  <img src="docs/montage/communication_serie.webp" alt="Liaison série UART" width="48%">
</p>
<p>
  <img src="docs/montage/pince.webp" alt="Pince pogo" width="48%">
  <img src="docs/montage/pince_programmation.webp" alt="Programmation avec la pince" width="48%">
</p>

---

## Le challenge

Il y a un **petit, tout petit challenge**.

À vous de trouver **comment parler à ce sapin**. Il ne faut pas chercher très loin : il y a un **indice sous le sapin** (c'est presque un cadeau !) et dans ce README.

Ensuite, quelques **mots-clés** vous permettront de faire clignoter le sapin mais aussi de résoudre des challenges. Pas la peine d'utiliser un LLM, c'est vraiment simple.

Je vais mettre un petit CTFd pour mettre les réponses: **<http://ec2-16-171-15-179.eu-north-1.compute.amazonaws.com:5666>**

- **11 challenges**, du **14 au 24 décembre**.
- Les jours passés sont consultables et répondables ; les jours futurs, jamais (enfin en cherchant bien, y'a moyen).
- Les flags sont en sous cette forme : `FLAG{s4p1n_<réponse_leet>_2026}`.

### En bonus

- **Bonus 1** : à une certaine date, le sapin vous fait de l'oeil… décodez le message.
- **Bonus 2** : il y a une **commande cachée** à retrouver dans le firmware. Saurez-vous dumper le firmware et le reverser ?


---

## Écueils rencontrés

- **Pas de pince de programmation** : j'ai dû en construire une. [la pince](docs/montage/pince.webp), [en situation](docs/montage/pince_programmation.webp).
- **Le CH32 utilise un protocole particulier** qui se programme habituellement avec un **WCH-LinkE**. Je l'ai commandé sur AliExpress, il n'a jamais été livré ; je suis donc passé par **PicoRVD** ([github.com/aappleby/picorvd](https://github.com/aappleby/picorvd)).
- **Les PCB ont mis presque un mois à arriver** : la production a donc été réalisée sur ce qui devait être le proto. En voyant le délai, je suis passé de **5 à 50 pièces**.
- **L'étoile** : j'avais prévu une étoile avec une queue qui touchait la LED adressable, en pensant naïvement que la lumière remonterait jusqu'à l'étoile. J'ai donc refait des étoiles plus courtes et creuses, et ajouté une série de **fibres optiques**.
- **Les fibres** : les câbles d'origine faisaient 12 fibres. Avec les enveloppes, on ne pouvait en mettre que 3 au maximum, pas assez. J'ai donc « dénudé » les fibres pour en mettre environ **24**, sur **10 à 15 cm** : 24 fibres × 50 (le maximum à tirer).
- **Coller la base du tube** : pas sûr que ce soit une bonne idée. Cela déborde un peu, et si ça bouge, ça peut arracher la **LED 2×2** soudée sur le PCB et donc perdre aussi les LEDs du ruban.
- **Les piles** : j'avais fait le calcul de consommation mais j'ai oublié un point :  les **WS2812B consomment aussi quand elles sont éteintes** (et c'est logique). L'autonomie pourrait donc ne pas dépasser **deux semaines**.
- **la battterie pour RTC** : j'avais mis un support pour une pile bouton mais je ne sais pas pourquoi l'empreinte PCB n'est pas bonne.... du coup j'ai du mettre des piles boutons que l'on met pour les cartouches de console. Bien sur la taille n'est pas tout à fait la même et j'ai plié un peu les pattes. c'est vraiment de la bidouille....


Have fun !
