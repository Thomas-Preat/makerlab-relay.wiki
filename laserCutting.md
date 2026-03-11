# Laser Cutting

## Logiciel

- LightBurn

## Création

- 2 possibilités :
  - créer ton propre schéma (il y a pleins de tutos sur youtube pour prendre en main LightBurn)
  - utiliser un site pour exporter les fichiers (ex: [card holder](https://boxes.hackerspace-bamberg.de/?language=fr))

## Utilisation

- Branche le laser sur la prise et sur ton ordinateur.
- Normalement, lightBurn détectera la machine. Si ce n'est pas le cas, éteinds et rallume la machine et/ou débranche le câble USB-A. Si le problème persiste, tetste avec un autre ordi.
    <details>
    <img alt="Détection automatique du laser dans LightBurn" src="img/laserCutting/detecter_laser.png" />
    </details>
- Le laser doit se deplacer automatiquement en bas a gauche.
- Dans la console, tape `g92 x0 y0 z0` pour remettre les axes a zero.
- Place ta planche sur la surface de travail
- Dans la section _déplacer_, dirige le laser pour le positionner à ta convenance. Le bouton `home` permet de positioner le laser en `0,0,0`
    <details>
    <img alt="Déplacement manuel de la tête laser" src="img/laserCutting/deplacer_laser.png" />
    </details>
- Descends le laser (via `lightBurn` ou les molettes de la machine) jusqu’à ce que le cache rouge effleure la cale transparente puis enlève la cale.
- Gere tes calques (d’abord dessiner, puis decouper)
- Avec le bouton `Cadrer`, tu peux vérifier si ta zone de découpe est bien mise
    <details>
    <img alt="Cadrage de la zone de découpe" src="img/laserCutting/cadrage.png" />
    </details>
- Si tout est bon, tu peux démarrer la découpe
    <details>
    <img alt="Démarrage de la découpe dans LightBurn" src="img/laserCutting/demarrer.png" />
    </details>

## Parametres d’utilisation

J'ai indiqué quelques recommandations pour chaque nombre de passage pour éviter au maximum les brûlures. A adapter en fonction des préférences. Il y a les mesures pour du bois de 4 mm et de 3 mm. Pour des tests avec d'autres épaisseurs, il y a le fichier [metrique.lbrn2](https://github.com/Thomas-Preat/Stage-EPHEC-2026/blob/main/file_laser_cutting/metrique.lbrn2) (_Ne pas oublier de vérifier les paramètres du fichier_).

### Bois 4mm

<details>
<h4> Recommandations</h4>

| nom      | vitesse | puissance(%) | nb passage |
| -------- | ------- | ------------ | ---------- |
| découpes | 300     | 60           | 4          |
|          | 300     | 80           | 3          |
| lignes   | 3000    | 40           | 4          |
|          | 3000    | 40           | 3          |
|          | 3000    | 60           | 2          |
|          | 1000    | 40           | 1          |

#### Toutes les possibilités

<details>
<img alt="Résultats métriques de découpe pour bois 4 mm" width="50%" src="img/laserCutting/metrique4mm.jpg" />
</details>

</details>

---

### Bois 3mm

<details>
<h4> Recommandations</h4>

| nom      | vitesse | puissance(%) | nb passage |
| -------- | ------- | ------------ | ---------- |
| découpes | 300     | 60           | 4          |
|          | 300     | 80           | 3          |
| lignes   | 300     | 60           | 2          |
|          | 300     | 50           | 3          |
|          | 600     | 70           | 4          |
|          | 1000    | 40           | 1          |

#### Toutes les possibilités

<details>
<img alt="Résultats métriques de découpe pour bois 3 mm"  src="img/laserCutting/metrique3mm.jpg" />
</details>
</details>

---

### Remplissage

<details>
<img alt="Exemple de remplissage laser" width="40%" src="img/laserCutting/remplissage.jpg" />
</details>
