# CNC pour PCB

# comparaison CAM (Computer Assisted Manufacturing)

## FlatCam

| avantages                            | incovénients                                   |
| ------------------------------------ | ---------------------------------------------- |
| Extrêmement fiable                   | Installation parfois difficile (Python / PyQt) |
| Très précis pour l'isolation routing | Versions instables selon OS                    |
| Automatisable (scripts)              | Interface vieillissante                        |
| Aucun problème graphique             | Peut nécessiter des corrections manuelles      |
| Léger et rapide                      |                                                |

=> Très puissant mais fragile. Excellent une fois configuré correctement.

## pcb2gcode

| avantages                            | incovénients                     |
| ------------------------------------ | -------------------------------- |
| Extrêmement fiable                   | Pas d'interface graphique        |
| Très précis pour l'isolation routing | Configuration initiale technique |
| Automatisable (scripts)              | Moins visuel pour débutant       |
| Aucun problème graphique             |
| Léger et rapide                      |

=> La solution la plus robuste techniquement.

## CopperCam

| avantages                       | incovénients               |
| ------------------------------- | -------------------------- |
| Très simple d'utilisation       | Payant (licence hobby)     |
| Stable                          | Windows uniquement         |
| Import direct Gerber + Excellon | Moins flexible que FlatCAM |
| Paramétrage rapide              |
| Idéal CNC 3018                  |

=> Le meilleur compromis simplicité/fiabilité et si le prix n'est pas un frein.

## Fusion 360 (manufacturing workspace)

| avantages                | incovénients             |
| ------------------------ | ------------------------ |
| Interface moderne        | Non conçu pour PCB       |
| Simulation d'usinage     | Préparation très longue  |
| Gestion d'outils avancée | Gestion d'outils avancée |
| Post‑processeur GRBL     | Post‑processeur GRBL     |

=> Fonctionne pour cartes simples uniquement. Pas recommandé pour PCB
complexes.

## [EasyTrace 5000](https://cam.eltryus.design)

| avantages                       | incovénients                      |
| ------------------------------- | --------------------------------- |
| Interface web, rien à installer | Projet récent, moins éprouvé      |
| Import direct Gerber + Excellon | Nécessite une connexion internet  |
| Génération G-code rapide        | Moins de documentation disponible |
| Pensé pour CNC type 3018        | Moins de paramétrage avancé       |
| Gratuit                         |                                   |

=> Solution moderne et accessible. Idéal pour débuter rapidement sans installation.

# workflow 1

`Fusion 360/Eagle → OpenBuilds CONTROL → CNC`

## Utilisation

### Schéma

1. Conception électronique
2. Nouveau schéma
   <details>
   <img alt="new" width="75%" src="img/PCB/nouveau_schema.png" />
   </details>
3. Créer le schéma voulu (les bons composants sont un peu dur à trouver. Dans la partie détail ci-dessous, voici un problème que j'ai rencontré):
   <details>
   Dans la partie <i>Placer des composants</i>, pour les résistances, il faut changer le type de variante en <b>AXIAL-x.xMM</b>
   <img alt="resistance" width="75%" src="img/PCB/resistor.png" />
   </details>

### PCB

1. Quand le schéma est terminé, cliquer sur `Basculer` pour créer le PCB
   <details>
   <img alt="basculer" width="75%" src="img/PCB/basculer.png" />
   </details>
2. Placer correctement les composants.
3. Quand tous les composants sont bien placés, place au routage manuel (cad dessiner les chemins entre les composants).
   <details>
   <img alt="routage" width="75%" src="img/PCB/routage.png" />
   </details>

   Mettez la largeur de piste à 12 mil. Ensuite, reliez vos différents composants selon les lignes jaunes. Il ne faut pas que les routes s'entrecroisent.

4. ajouter dossier pcb-gcode master

   Afin de pouvoir créer le fichier gcode en lien avec le pcb créer à l'instant, il faut modifier le chemin de répertoire pour UPL. Choississez le répertoire `pcb-gcode-master`
   <details>
    <img alt="ULP" width="75%" src="img/PCB/path_ULP.png" />
    </details>

5. Config

   Ci dessous, se trouve les configs recommandées pour la CNC du makerlab. A adapter en fonction de la machine utilisée
   <details>
    <img alt="ULP" width="75%" src="img/PCB/single_pass.png" />
    <img alt="ULP option" width="75%" src="img/PCB/optionULP.png" />
    <img alt="gcode option" width="75%" src="img/PCB/gcodeOption.png" />
    </details>
   Pour plus d'explications, il faut se référer à la doc de Victor Grand-Jean

6. Emplacement fichier

   Contrairement à Eagle qui stocke les projets localement, Fusion 360 les stocke dans son cloud. Il se trouve dans un dossier local caché qu’Autodesk appelle le _cache de travail_. Tu peux retrouver ton dossier à cet emplacement : `C:\Users\<user>\AppData\Local\Temp\Neutron\ElectronFileOutput`. Il faudra encore trouver lequel correspond au bon projet. Quand il est trouvé, copie le dossier à un endroit plus facile à trouver et renomme le

### Problèmes

En plus des soucis rencontrés ci-dessus, un autre est que Fusion 360 ne support pas `pcb-gcode-master`. Il génère les fichiers mais ils sont vides car une des dépendances nécessaire est obselète. En chipotant, il est possible de garder ce workflow mais ça devient très technique

# Workflow 2

`KiCad → EasyTrace 5000 → OpenBuilds CONTROL → CNC`

## Utilisation

### schéma

### PCB

### CAM ([EasyTrace 5000](https://cam.eltryus.design))

### CNC
