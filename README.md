# Comparateur de plannings Excel

Outil web qui compare deux versions d'un planning Excel et liste chaque modification, avec son motif.

> Les fichiers de ce dépôt sont des plannings de démonstration, avec des noms fictifs.

## Contexte

Dans un centre d'appels, le planning de la semaine change souvent après sa première diffusion : changement d'horaire, congé, absence, arrêt maladie, retour de repos. Comparer deux versions à l'œil prend du temps et laisse passer des erreurs. Cet outil fait la comparaison automatiquement.

## Fonctionnalités

- Dépôt des deux fichiers Excel (planning initial et planning partagé) par glisser-déposer.
- Comparaison jour par jour pour chaque conseiller.
- Pour chaque modification : conseiller, type de contrat, date, horaire avant et après, et motif du changement (congé, absence, congé maladie, récupération, retour de repos, modification d'horaire).
- Tableau de synthèse par tranche horaire : conseillers planifiés et présents, temps plein et temps partiel, absences par type, taux de présence.
- Filtre par date, vue tableau ou graphique.
- Export du tableau de synthèse en Excel et du graphique en image.
- Un seul fichier HTML : les fichiers sont traités dans le navigateur, rien n'est envoyé sur un serveur.

## Technologies

HTML, CSS, JavaScript, SheetJS (lecture et écriture des fichiers Excel), JSZip.

## Captures d'écran

**Résultat de la comparaison**

![Résultat de la comparaison](captures/comparaison.png)

**Tableau de synthèse**

![Tableau de synthèse](captures/synthese.png)

## Utilisation

1. Ouvrir la démo en ligne : https://mohamed-idris-djebiri.github.io/comparateur-planning-excel/
2. Télécharger les deux fichiers du dossier `exemple` : `planning-v1.xlsx` et `planning-v2.xlsx`.
3. Déposer `planning-v1.xlsx` dans « Planning Initial » et `planning-v2.xlsx` dans « Planning Partagé ».
4. Cliquer sur « Comparer les fichiers » : 10 modifications sont détectées.
