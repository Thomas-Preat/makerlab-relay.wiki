# CNC pour PCB

# comparaison CAM (Computer Assisted Manufacturing)

## FlatCam

| avantages                         | incovénients                                         |
| --------------------------------- | ---------------------------------------------------- |
| Gratuit et open-source            | Installation parfois difficile (Python / PyQt)       |
| Conçu spécifiquement pour les PCB | Versions instables selon OS                          |
| Très précis pour l'isolation      | Interface vieillissante                              |
| Réglages CAM très avancés         | Peut nécessiter des corrections manuelles            |
| Compatible KiCad nativement       | Pas compatible avec les dernières versions de Python |

=> Très puissant et excellent une fois configuré correctement mais très complexe à installer et nécessite une version antérieur de python donc risqué

## pcb2gcode

| avantages                       | incovénients                                       |
| ------------------------------- | -------------------------------------------------- |
| Fonctionne en ligne de commande | Pas d'interface graphique (nécessite pcb2gcodeGUI) |
| Très fiable sur les Gerbers     | Configuration initiale technique                   |
| Automatisable via scripts       | Moins visuel pour débutant                         |
| Léger et rapide                 |
| Résultats reproductibles        |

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
   <img alt="Nouveau schéma dans Fusion 360" width="75%" src="img/PCB/nouveau_schema.png" />
   </details>
3. Créer le schéma voulu (les bons composants sont un peu dur à trouver. Dans la partie détail ci-dessous, voici un problème que j'ai rencontré):
   <details>
   Dans la partie <i>Placer des composants</i>, pour les résistances, il faut changer le type de variante en <b>AXIAL-x.xMM</b>
   <img alt="Choix de la variante de résistance AXIAL" width="75%" src="img/PCB/resistor.png" />
   </details>

### PCB

1. Quand le schéma est terminé, cliquer sur `Basculer` pour créer le PCB
   <details>
   <img alt="Bouton Basculer vers l’éditeur PCB" width="75%" src="img/PCB/basculer.png" />
   </details>
2. Placer correctement les composants.
3. Quand tous les composants sont bien placés, place au routage manuel (cad dessiner les chemins entre les composants).
   <details>
   <img alt="Routage manuel des pistes PCB" width="75%" src="img/PCB/routage.png" />
   </details>

   Mettez la largeur de piste à 12 mil. Ensuite, reliez vos différents composants selon les lignes jaunes. Il ne faut pas que les routes s'entrecroisent.

4. ajouter dossier pcb-gcode master

   Afin de pouvoir créer le fichier gcode en lien avec le pcb créer à l'instant, il faut modifier le chemin de répertoire pour UPL. Choississez le répertoire `pcb-gcode-master`
   <details>
   <img alt="Chemin du dossier ULP pcb-gcode-master" width="75%" src="img/PCB/path_ULP.png" />
    </details>

5. Config

   Ci dessous, se trouve les configs recommandées pour la CNC du makerlab. A adapter en fonction de la machine utilisée
   <details>
   <img alt="Configuration single pass pour PCB" width="75%" src="img/PCB/single_pass.png" />
   <img alt="Options ULP pour génération du G-code" width="75%" src="img/PCB/optionULP.png" />
   <img alt="Options de sortie G-code" width="75%" src="img/PCB/gcodeOption.png" />
    </details>
   Pour plus d'explications, il faut se référer à la doc de Victor Grand-Jean

6. Emplacement fichier

   Contrairement à Eagle qui stocke les projets localement, Fusion 360 les stocke dans son cloud. Il se trouve dans un dossier local caché qu’Autodesk appelle le _cache de travail_. Tu peux retrouver ton dossier à cet emplacement : `C:\Users\<user>\AppData\Local\Temp\Neutron\ElectronFileOutput`. Il faudra encore trouver lequel correspond au bon projet. Quand il est trouvé, copie le dossier à un endroit plus facile à trouver et renomme le

### Problèmes

En plus des soucis rencontrés ci-dessus, un autre est que Fusion 360 ne support pas `pcb-gcode-master`. Il génère les fichiers mais ils sont vides car une des dépendances nécessaire est obselète. En chipotant, il est possible de garder ce workflow mais ça devient très technique

# Workflow 2

`KiCad → FlatCam → OpenBuilds CONTROL → CNC`

## Utilisation

### schéma

### PCB

### CAM (FlatCam)

#### installation

- Librairie sur => https://www.lfd.uci.edu/~gohlke/pythonlibs/
- Installation Python3.8.2.exe => https://www.python.org //Activé la route dans le Path.
- Ouvrir Cmd.exe en Admin.

```
pip install PyQt5
python -m pip install --upgrade pip
pip install Matplotlib
pip install Shapely
pip install GEOS
pip install svg.path
pip install scipy
pip install simplejson
pip install Rtree‑0.9.4‑cp38‑cp38‑win32.whl
pip install numpy‑1.18.4+mkl‑cp38‑cp38‑win32.whl
```

- Install x64 redistribuable VC++ : https://aka.ms/vs/16/release/vc_redist.x64.exe
- Install FlatCam => https://bitbucket.org/jpcgt/flatcam/downloads/

PS : intègre le langage Français.
Attention, les virgules sont a placé au format Anglais c'est-à-dire avec un point.
site de communication avec Marius Stanciu ;

### Raison arrêt d'installation

Certains packages nécessitent une vieille version de python (pré python3)

# Workflow 3

`KiCad → pcb2gcode → OpenBuilds CONTROL → CNC`

## Utilisation

### schéma (Kicad)

- faites votre schéma comme bon vous semble
- choisissez judicieusement les footprints des composants pour la suite
- taille trou : 1mm diamètre

### PCB (Kicad)

- taille des routes minimales : 0.8mm
- taille max schéma 90mm x 70mm
- se mettre dans la face `edge-cut` et entourer les composants d'un rectangle (pas besoin de plot cette face par après)

1. Aller dans `File` :
   - désactiver l'option `Use extended X2 format`

2. Plot :
   Cocher les différentes couches désirées parmis les suivantes :
   - nom-F_Cu.gbr
   - nom-B_Cu.gbr
     Puis cliquer sur `Plot`

3. Drill :
   - Pour les fichiers Drill, cliquer sur `Generate Drill Files...`
   - cocher PTH and NPTH in single file
   - Generate

### CAM (pcb2gcode)

#### Installation de pcb2gcodeGUI

1. Télécharger pcb2gcodeGUI depuis https://github.com/pcb2gcode/pcb2gcodeGUI/releases.
2. Extraire le .zip dans un dossier simple

#### Utilisation de pcb2gcodeGUI

1. Lancer pcb2gcodeGUI.exe
2. Importer les fichiers `.gbr`
3. définir un dossier pour les outputs
4. set up paramètres pour common, mill, drill et outline
5. start

#### Utilisation de pcb2gcodeLaunch

Le script `pcb2gcodeLaunch.py` automatise l'appel à pcb2gcode avec nettoyage des fichiers Gerber et du G-code pour compatibilité GRBL.

##### Prérequis

- Python 3 installé
- pcb2gcodeGUI extrait (contient `pcb2gcode.exe`)
- Fichiers Gerber exportés depuis KiCad (voir étape PCB ci-dessus)

##### Lancement

```bash
python pcb2gcodeLaunch.py
```

Le menu principal propose :

| Option | Action                                                               |
| ------ | -------------------------------------------------------------------- |
| 1      | Lancer pcb2gcode (demande le dossier et le nom de base des fichiers) |
| 2      | Modifier les paramètres (sauvegardés dans `pcb2gcode_config.json`)   |
| 3      | Afficher les paramètres actuels                                      |
| 4      | Nettoyer des fichiers G-code existants pour compatibilité GRBL       |
| 5      | Quitter                                                              |

##### Option 1 — Lancer pcb2gcode

Le script demande :

1. Le chemin du dossier contenant les fichiers `.gbr` et `.drl`
2. Le nom de base des fichiers (ex: `binaire` pour `binaire-F_Cu.gbr`)
3. La taille du pcb

Il effectue ensuite automatiquement :

- Vérification de la présence des 3 fichiers requis (Front, Back, Drill)
- Nettoyage des métadonnées X2 (`G04 #@!`) des fichiers Gerber (incompatibles avec pcb2gcode)
- Génération du G-code via pcb2gcode
- Nettoyage du G-code généré pour GRBL (suppression de `G64`, `M6`, `M0`, `G04 P0`)

Les fichiers `.ngc` sont générés dans un sous-dossier `output/`.

##### Option 2 — Modifier les paramètres

Les paramètres sont stockés dans `pcb2gcode_config.json`. Valeurs par défaut recommandées pour la CNC du makerlab :

| Paramètre       | Valeur | Description                                  |
| --------------- | ------ | -------------------------------------------- |
| zsafe           | 5      | Hauteur de sécurité (mm)                     |
| zchange         | 2      | Hauteur de changement d'outil (mm)           |
| zwork           | -0.08  | Profondeur de gravure d'isolation (mm)       |
| zdrill          | -2     | Profondeur de perçage (mm)                   |
| zcut            | -2     | Profondeur de découpe du contour (mm)        |
| cut-feed        | 300    | Vitesse d'avance de découpe (mm/min)         |
| cut-speed       | 15000  | Vitesse broche découpe (tr/min)              |
| cut-infeed      | 0.5    | Profondeur par passe de découpe (mm)         |
| mill-feed       | 360    | Vitesse d'avance fraisage (mm/min)           |
| mill-vertfeed   | 360    | Vitesse d'avance verticale fraisage (mm/min) |
| mill-speed      | 15000  | Vitesse broche fraisage (tr/min)             |
| cutter-diameter | 0.1    | Diamètre de la fraise (mm)                   |
| drill-feed      | 300    | Vitesse d'avance perçage (mm/min)            |
| drill-speed     | 15000  | Vitesse broche perçage (tr/min)              |
| metric          | true   | Unités en mm                                 |
| vectorial       | true   | Requis pour voronoi                          |
| voronoi         | true   | Isolation par diagramme de Voronoï           |
| zero-start      | true   | Place le passage en x, y > 0                 |
| ...             | ...    | ...                                          |

### CNC

#### Préparation

1. Connecter l’Arduino à l’ordinateur à l’aide du câble USB.
2. Lancer OpenBuilds Control sur l’ordinateur.
3. Sélectionner le port COM correspondant à l’Arduino, puis cliquer sur Connect.

<img alt="Connexion de la CNC dans OpenBuilds Control" width="50%" src="img/PCB/connectCNC.png" />

4. À l’arrière de la CNC, relever le disjoncteur afin de mettre la machine sous tension.
5. Installer le PCB sur le support prévu à cet effet.
6. Serrer les deux clamps à l’aide d’une clé plate.

#### Calibration

7. Refermer la porte de la machine. (il faut que le switch en haut à gauche de la porte soit actif)
8. Cliquer sur le bouton Home All.
   - La machine monte en Z puis se positionne en X0 Y0.

     <img alt="Commande Home All dans OpenBuilds Control" width="50%" src="img/PCB/homeALL.png" />

9. Vérifier que la mise à zéro est correcte.
   - Si nécessaire, cliquer sur les coordonnées et entrer 0 manuellement.

     <img alt="Initialisation manuelle des coordonnées" width="50%" src="img/PCB/initManuelle.png" />

10. S’éloigner du bord du PCB (par exemple X2 Y2).
11. Ouvrir la porte et connecter l’aimant du palpeur sur la broche, puis refermer la porte. (!! Le bouton de drill doit être sur off!!)

<img alt="Connexion du palpeur à la broche" width="50%" src="img/PCB/palpeur.png" />

12. Cliquer sur Probe.

<img alt="Lancement de la commande Probe" width="50%" src="img/PCB/probe.png" />

13. Dans la fenêtre qui s’ouvre :
    - sélectionner le palpeur utilisé
    - indiquer une taille de 0 mm dans notre cas (si un autre type de palpeur est utilisé, entrer la valeur la plus précise possible, par exemple 0,01 mm).

14. Valider la procédure (ilfaut que le bouton bleu affiche le message suivant pour que le test se fasse correctement : ).
15. Une fois la calibration terminée, ouvrir la porte et retirer l’aimant de la broche.

#### Usinage

16. Ouvrir le fichier G-Code généré par pcb2gcode.

   <img alt="Ouvrir Gcode" width="50%" src="img/PCB/openGCODE.png" />

18. Vérifier la visualisation du tracé afin de confirmer que le parcours correspond bien au PCB.

19. Allumer la broche d’usinage.

    <img alt="allumer probe" width="50%" src="img/PCB/OnProbe.jpg" />

20. Refermer la porte.
21. Lancer l’usinage.
22. Une fois la gravure terminée :
    - ouvrir la porte
    - changer d’outil
      - pour les routes (0,1mm diamètre):

        <img alt="tête_routage" width="50%" src="img/PCB/IMG_2948.jpg" />

      - pour le perçage (1mm diamètre):

        <img alt="tête_perçage" width="50%" src="img/PCB/IMG_2950.jpg" />

      - pour la découpe (3mm diamètre):

        <img alt="tête_découpe" width="50%" src="img/PCB/IMG_2949.jpg" />

    - procéder au perçage (même opération que pour la gravure mais pas le même outil)

23. Pour découper le PCB, entrer dans la console du G-code

valeur du rectangle à changer : G01 X _aa_ et G01 Y _bb_. _aa_ et _bb_ étant la taille du pcb

```
G21         		; mm
G90        		; absolu
G00 X-2 Y-2 Z5
; --- Passe 1 ---	; Optionnelle
G01 Z-0.4 F300 	; F = vitesse en mm/s
G01 X60 		; longueur du PCB + 2
G01 Y55		; largeur du PCB + 2
G01 X-2
G01 Y-2
; --- Passe 2 ---
G01 Z-0.8
G01 X60
G01 Y55
G01 X-2
G01 Y-2
; --- Passe 3 ---
G01 Z-2
G01 X60
G01 Y55
G01 X-2
G01 Y-2
G00 Z5
G00 X0 Y0
```

**ATETNION** après chaque changement d’outil, il est obligatoire de recalibrer l’axe Z à l’aide du palpeur.

#### Fin de l’opération

24. Éteindre la broche d’usinage.
25. Couper l’alimentation générale à l’aide du disjoncteur.
26. Retirer le PCB.
