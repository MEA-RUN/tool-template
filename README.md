# Tool template

Ce template sert à créer un outil autonome affichable dans le panneau droit de
Reef. Un outil est un site statique : il doit fonctionner sans serveur et avoir
un point d'entrée `index.html`.

## Démarrage

1. Créez un dépôt depuis ce template.
2. Renommez `index.example.html` en `index.html`.
3. Renommez `metadata.example.yml` en `metadata.yml` et renseignez les champs.
4. Placez tous les fichiers nécessaires à côté de `index.html` ou dans des
   sous-dossiers avec des chemins relatifs.

Le workflow de validation vérifie le manifeste et la présence du point
d'entrée. Le dépôt d'un sujet référence ensuite cet outil par son nom GitHub et
une branche, un tag ou un SHA.

## Contrat du manifeste

- `id` : identifiant URL stable, en minuscules avec tirets.
- `name` : nom affiché.
- `version` : version sémantique de l'outil.
- `description` : courte explication.
- `author` : auteur ou équipe.
- `entrypoint` : chemin du fichier HTML, généralement `index.html`.
Template for creating interactive Reef tools
