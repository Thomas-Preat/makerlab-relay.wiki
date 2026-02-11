# Laser Cutting

## Installation

- Installe LightBurn sur ton ordinateur.

## Utilisation

- Branche le laser sur la prise et sur ton ordinateur.
- Le laser doit se deplacer automatiquement en bas a gauche.
- Dans la console, tape `g92 x0 y0 z0` pour remettre les axes a zero.
- Place ta planche sur la surface de travail (utilise les petits plots pour limiter les brulures).
- Avec les flèches, éloigne le laser du bord puis descends-le avec la molette (ne pas activer le capteur ; si ca arrive, entre `$h`).
- Descends le laser jusqu’a ce que le cache rouge effleure la cale transparente.
- Gere tes calques (d’abord dessiner, puis decouper). Des exemples sont normalement au-dessus du laser.

## Parametres d’utilisation

| type                | vitesse | puissance | nombre de passages |
| ------------------- | ------- | --------- | ------------------ |
| decoupes (lignes)   | 300     | 80        | 3                  |
| texte (remplissage) | 4000    | 60        | 1 + hachurage      |
