# Suivi Bloc

Une appli iPhone pour suivre tes patients de bloc : les gestes, l'évolution, et les contrôles à convoquer.

## Ce que contient le dossier

| Fichier | Rôle |
|---|---|
| `index.html` | L'appli complète (interface, chiffrement, stockage) |
| `sw.js` | Permet le fonctionnement hors ligne |
| `manifest.webmanifest`, `icon-180.png`, `icon-512.png` | Nom et icône sur l'écran d'accueil |

## Mise en ligne (une seule fois, environ 10 minutes, sur ordinateur)

1. Crée un compte gratuit sur https://github.com.
2. Clique sur **New repository**. Donne-lui un nom, par exemple `suivi-bloc`, choisis **Public**, puis clique sur **Create repository**.
3. Clique sur **uploading an existing file**. Glisse **tous les fichiers** (décompressés, pas le zip), puis clique sur **Commit changes**.
4. Va dans **Settings → Pages**. Dans **Source**, choisis *Deploy from a branch*, puis la branche `main` et le dossier `/ (root)`. Clique sur **Save**.
5. Attends 1 à 2 minutes. L'adresse sera `https://TON-PSEUDO.github.io/suivi-bloc/`.

Seul le *code* est public. Aucune donnée patient n'est envoyée sur GitHub ni nulle part ailleurs. La page est d'ailleurs configurée pour ne pouvoir contacter aucun autre site.

## Installation sur l'iPhone

1. Ouvre l'adresse dans **Safari**.
2. Touche **Partager**, puis **Sur l'écran d'accueil**, puis **Ajouter**.
3. Ouvre toujours l'appli **depuis l'icône**. Les données de l'icône et celles d'un onglet Safari sont séparées.

## Sécurité et données

- Tout est stocké sur le téléphone, chiffré en AES-256. La clé est dérivée de ton mot de passe (PBKDF2, 600 000 itérations).
- **Il n'existe aucune réinitialisation du mot de passe.** Si tu l'oublies, les données sont perdues, sauf si tu as une sauvegarde dont tu connais le mot de passe.
- L'appli se verrouille automatiquement (après 5 minutes par défaut, réglable). Elle se verrouille aussi après 2 minutes passées en arrière-plan.
- **Sauvegarde** : Réglages → Exporter une sauvegarde chiffrée, puis « Enregistrer dans Fichiers » (iCloud Drive). Le fichier est illisible sans le mot de passe. Un bandeau te le rappelle tous les 14 jours.
- **Changement de téléphone** : installe l'appli sur le nouveau téléphone, puis choisis « Restaurer une sauvegarde » au premier lancement.
- Les rappels envoyés au Calendrier ne contiennent jamais le nom du patient : seulement l'IPP, ou les initiales et l'IPP.

## Mise à jour de l'appli

Remplace `index.html` dans le dépôt GitHub. Si tu modifies aussi `sw.js`, change le numéro `CACHE = 'suivi-bloc-v1'` en `v2`. L'iPhone récupère la nouvelle version à la prochaine ouverture avec du réseau. Les données ne sont pas touchées.
