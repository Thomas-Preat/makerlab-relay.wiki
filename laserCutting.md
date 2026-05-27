# Laser Cutting

## Logiciel

- LightBurn ([chaine youtube](https://www.youtube.com/@lightburnsoftware7189))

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
- Dans la console, tape `g92 x0 y0 z0` pour remettre les axes a zero. Sans cette commande, le laser n'est pas centré correctement et se déplacera au dela des limites physiques de la machine.
- Place ta planche sur la surface de travail
- Dans la section _déplacer_, dirige le laser pour le positionner à ta convenance. Le bouton `home` permet de positioner le laser en `0,0,0`
    <details>
    <img alt="Déplacement manuel de la tête laser" src="img/laserCutting/deplacer_laser.png" />
    </details>
- Descends le laser (via `lightBurn` ou les molettes de la machine) jusqu’à ce que le cache rouge effleure la cale transparente puis enlève la cale.
- Gere tes calques (d’abord dessiner, puis decouper).
    <details>
    <img alt="Déplacement manuel de la tête laser" src="img/laserCutting/opti_decoupe.png" />
    </details>
- Avec le bouton `Cadrer`, tu peux vérifier si ta zone de découpe est bien mise. Dans les options d'optimisation, il possible de changer l'ordre des coupes. (voir la section dédiés dans **Fonctionnalités utiles**)
    <details>
    <img alt="Cadrage de la zone de découpe" src="img/laserCutting/cadrage.png" />
    </details>
- Si tout est bon, tu peux démarrer la découpe
    <details>
    <img alt="Démarrage de la découpe dans LightBurn" src="img/laserCutting/demarrer.png" />
    </details>

## Parametres d’utilisation

J'ai indiqué quelques recommandations pour chaque nombre de passage pour éviter au maximum les brûlures. A adapter en fonction des préférences. Il y a les mesures pour du bois de 4 mm et de 3 mm. Voir aussi planches de tests qui trainent dans le makerlab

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

## fonctionnalités utiles

### tracer l'image

Grâce à l'option `Tracer l'image`, il possible de transformer une image en un format compréhensible par ligthburn. L'option se trouve dans `Outils > Tracer l'image` ou après avoir sélectionner l'image, `alt + t`

### Aperçu

Cette option permet de visualiser comment la découpeuse laser va faire son parcours. Une info utile visible dans cette option est le temps que ça va prendre. Un remplissage d'une forme augmente fortement le temps de découpe.

### Paramètre d'optimisation

Dans l'onglet `Laser`, il y a un bouton `Paramètre d'optimisation` qui permet de gagner un peu de temps et/ou éviter des pertes de bois. Par exemple, il est possible de faire en sorte de faire chaque groupe de forme un par un (tracer + découpe) à la place de tout tracer puis tout découper. Ce qui permet d'éviter de perdre toute une planche à cause d'un imprévu. ([vidéo explicative](https://youtu.be/w1hG1wv8tS4?si=oYMEtXWD7Yt3xqQb))

### sélection groupé

- Le groupe permet de lier plusieurs formes pour les manipuler en même temps.
- En vert, tu vois la sélection active. (déplacer la souris vers la gauche)
- En rouge, tu vois les autres éléments liés au même groupe. (déplacer la souris vers la droite)

### remplissage décalé

En plus des modes lignes et remplissage pour les calques, il y a aussi l'option `remplissage décalé` qui peut être utile pour des formes arrondies. Ce qui permet de gagner du temps sur le temps de découpe

### Booléen

En sélectionnant plusieurs formes, il est possible de les fusionner de différentes manières (union, intersection, soustraire). Une fonctionnalité utile liée, c'est l'assistant qui au survol de chaque type, montre le résultat que ça va donné. (`ctrl + b`)

### décaler les formes

`Décaler les formes` permet, en sélectionnant une forme, de la dupliquer vers l'extérieur ou l'intérieur pour imbriquer une même forme mais de tailles différentes sans devoir manuellement la dupliquer, changer la tailler, faire attention que les proportions restent correctes et centrer les formes (`ctrl + o`)

### répétition matricielle / circulaire

Via ces options, il est possible de dupliquer une forme pour créer une matrice contenant la forme sélectionnée. Exemple, après avoir finit de désigner un jeton de jeu, à la place de le dupliquer via `ctrl + d` et de replacer le tout pour prendre la place voulue, la répétition matricielle permet de choisir le nombre d'entité sur l'axe x et y désiré, ou indiquer la place maximum que ça doit prendre.

### Appliquer le chemin au texte

Il possible de faire suivre un chemin à un texte en sélection la forme et le texte désirés. Clique droit après la sélection, l'option `Appliquer le chemin au texte` sera proposé. Dans `Option de texte`, il est possible de changer l'alignement du texte avec la forme, l'espace qu'il prend, etc.

### Afficher le laser lors d'un cadrage

Voir le laser lors du cadrage facilite le placement de la planche ou vérifier que le laser n'aille pas à un endroit non désiré. Pour ça, il faut aller dans `Paramètre du périphérique > Paramètre de base > Autres options >` et activer :

- Activer le bouton de déclenchement du laser
- laser activé lors du cadrage : x,00% (de préférence une petite valeur)
