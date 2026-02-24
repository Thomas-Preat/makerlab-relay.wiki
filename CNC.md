# CNC pour PCB

## Logiciel

- Fusion 360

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

4. ajouter dossier pcb-gcode master.

   Afin de pouvoir créer le fichier gcode en lien avec le pcb créer à l'instant, il faut modifier le chemin de répertoire pour UPL. Choississez le répertoire `pcb-gcode-master`
   <details>
    <img alt="ULP" width="75%" src="img/PCB/path_ULP.png" />
    </details>
