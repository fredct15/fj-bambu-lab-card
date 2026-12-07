# FJ Bambu Lab Card v1.0.0

Carte Lovelace autonome pour Bambu Lab A1 et AMS Lite. Surveillance uniquement.

## HACS
Ajouter ce dépôt personnalisé en catégorie Dashboard (Lovelace), télécharger puis actualiser le navigateur.

## Configuration
```yaml
type: custom:fj-bambu-lab-card
title: Bambu Lab A1
prefix: a1_VOTRE_NUMERO_DE_SERIE
```
Utiliser le préfixe réel en minuscules. Les suffixes des entités doivent être en français.

## Installation manuelle
Copier le JS dans `/config/www/fj-bambu-lab-card/` et ajouter la ressource module `/local/fj-bambu-lab-card/fj-bambu-lab-card.js?v=1.0.0`.

## Limites
Bambu Handy ouvre la page officielle, pas une commande d'arrêt. Aucun poids restant AMS faute de mesure fiable. Installation HACS et rendu HA non testés en conditions réelles.
