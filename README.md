# CONNEX — Avant l'ouverture

Jeu HTML5 / Three.js (r128 via CDN cdnjs). Site statique : aucun build, aucune dépendance à installer.

## Structure (à la racine du dépôt)

```
index.html      structure + CSS + Three.js (CDN) + PostHog + <script src="./game.js" defer>
game.js         toute la logique du jeu (inchangée, 2 points d'accroche ajoutés)
experience.js   couche « test psychologique » (chargée avant game.js)
vercel.json     cache des médias
intro.mp4  screen.mp4
music_game.mp3  music_pause.mp3  music_menu.mp3
music_maze.mp3  music_director.mp3  (tous les médias sont à la racine)
```

## Déploiement
1. Dézipper, puis envoyer **le contenu** à la racine du dépôt GitHub (index.html doit être à la racine).
2. Vercel → *Add New Project* → importer le dépôt → Framework : **Other** → Deploy (rien d'autre à régler).

Tous les chemins sont relatifs (`./fichier`) et en minuscules (Vercel/GitHub sont sensibles à la casse).
Ouvrir `index.html` directement depuis le disque ne charge pas les sons/vidéos : utiliser Vercel ou `npx serve`.

## Progression
Les anciennes « fins » sont des **étapes** : petit message de 2 s (« Étape atteinte · … » + lien vers l'**arbre de progression**),
sans écran ni coupure du son. Sans suite possible (ex. trou du cirque), retour automatique à la boutique.

## PostHog (EU, clé publique déjà intégrée dans index.html)
Pas d'enregistrement de session, pas d'autocapture, aucun événement par frame. Événements envoyés :
`$pageview` (1 par chargement) · `partie_debut` · `retour_boutique` · `salle_changee` · `etape_atteinte` (`duree_secondes`) ·
`resume_deplacements` (positions [x,y] toutes les 2 s, `distance_totale`, envoyé à chaque changement de salle / étape / mort / fermeture) ·
`joueur_mort` (`x`, `y`, `salle`, `temps_survecu_secondes`) · `victoire` · `session_terminee` (`duree_secondes`, à la fermeture de l'onglet).
Identifiant anonyme stocké dans le navigateur (localStorage). Pensez à l'information des joueurs (RGPD) si votre public est en Europe.

## Couche « test psychologique » (experience.js)
Le jeu complet est conservé. Ajouts : trois cirques au final : rouge (la folie), vert (la folie 2, ancien cirque bleu recoloré) et bleu (la folie 3, nouveau, porte dans le cirque de l'inconnu),
des tirages « 3 chances sur 10 » (chiffre du code / banal / danger / utile plus tard), un code à 3 chiffres qui déclenche une panne de courant,
une série d'événements horodatés (`window.CXP.ev`, aussi envoyée à PostHog en `cx_*`) et une révélation finale personnalisée avec choix « se taire / fenêtre ».

Réglages par l'adresse : `#C0` (sans liste ni Voix), `#R0` (liste), `#R1` (interdiction contrôlante, défaut aléatoire sinon), `#NOREM` (la Voix ne commente pas les écarts),
`#RV0` / `#RV1` (révélation générique / personnalisée). Exemple : `https://votre-site.vercel.app/#R1-NOREM-RV1`.
Hors-liste = tout lieu autre que la boutique. Les prévisions scellées sont un modèle de base à remplacer par un modèle calibré.

Retiré : le choix « Démissionner / S'enfuir » du quai des colis, donc les étapes 5, 7, 8 et le chapitre du Directeur (arbre et condition de fin mis à jour). La lampe et l'infrarouge sont disponibles dès le départ.
