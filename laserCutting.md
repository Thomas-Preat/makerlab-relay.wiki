# Laser Cutting

## Installation

- Installe LightBurn
-

## Utilisation

- Branche le laser sur la prise et sur ton ordinateur.
- Normalement, lightBurn détectera la machine. Si ce n'est pas le cas, éteinds et rallume la machine et/ou débranche le câble USB-A. Si le problème persiste, tetste avec un autre ordi.
    <details>
    <img alt="image" src="img/detecter_laser.png" />
    </details>
- Le laser doit se deplacer automatiquement en bas a gauche.
- Dans la console, tape `g92 x0 y0 z0` pour remettre les axes a zero.
- Place ta planche sur la surface de travail
- Dans la section _déplacer_, dirige le laser pour le positionner à ta convenance. Le bouton `home` permet de positioner le laser en `0,0,0`
    <details>
    <img alt="image" src="img/deplacer_laser.png" />
    </details>
- Descends le laser (via `lightBurn` ou les molettes de la machine) jusqu’à ce que le cache rouge effleure la cale transparente puis enlève la cale.
- Gere tes calques (d’abord dessiner, puis decouper)
- Avec le bouton `Cadrer`, tu peux vérifier si ta zone de découpe est bien mise
    <details>
    <img alt="image" src="img/cadrage.png" />
    </details>
- Si tout est bon, tu peux démarrer la découpe
    <details>
    <img alt="image" src="img/demarrer.png" />
    </details>

## Parametres d’utilisation

| type                | vitesse | puissance | nombre de passages |
| ------------------- | ------- | --------- | ------------------ |
| decoupes (lignes)   | 300     | 80        | 3                  |
| texte (remplissage) | 4000    | 60        | 1 + hachurage      |
