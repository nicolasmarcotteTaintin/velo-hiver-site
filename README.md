# cycloapp.ca

Le site de CycloApp, servi par GitHub Pages depuis la branche `main` (domaine dans `CNAME`).
Pages statiques, sans outil de construction : ce qui est poussé est en ligne quelques minutes
plus tard.

## La règle : ces adresses ne bougent jamais

Les apps déjà installées, les fiches des stores et la config de Supabase ouvrent les adresses
ci-dessous. Une app publiée garde son code pendant des mois : renommer, déplacer ou effacer un de
ces fichiers casse un bouton dans des builds qu'on ne peut plus corriger.

GitHub Pages n'offre aucune redirection côté serveur. Une page « relais » ne suffit pas non plus :
elle perdrait la session que Supabase ajoute après le `#` de `confirmation.html`, et Apple ne suit
pas les redirections pour l'AASA. Donc une nouvelle version se fait **dans le même fichier**, à la
même adresse.

| Fichier | Qui en dépend | Ce qui casse si on le renomme ou l'efface |
|---|---|---|
| `confirmation.html` | Tous les builds (lien du courriel de confirmation, `emailRedirectTo`) ; liste des redirections d'Auth chez Supabase | Le compte est confirmé, mais l'usager tombe sur une page 404 après avoir cliqué le lien |
| `conditions.html` | Tous les builds (phrase sous l'inscription, puis « Compléter mon profil ») | Lien légal mort dans l'app : motif de refus à la revue |
| `confidentialite.html` | Tous les builds ; fiche App Store (FR et EN) ; fiche Google Play | Lien légal mort dans l'app et dans les deux fiches |
| `supprimer-compte.html` | Fiche Google Play (suppression de compte et des données) | L'adresse de suppression exigée par Google ne répond plus |
| `licences.html` | « À propos et licences », dans les builds qui suivront la 1.4.8 | Les licences des logiciels libres ne sont plus lisibles depuis l'app |
| `etat.json` | Lu tout seul par l'app, dans les builds qui suivront la 1.4.8 : annonce d'un entretien ou d'une panne du serveur | Plus aucun moyen de prévenir les usagers quand Supabase est arrêté |
| `donnees-ouvertes.html`, `en/open-data.html` | Liens des conditions et de la politique (FR et EN) | Lien mort dans les textes que les usagers ont acceptés |
| `en/privacy.html`, `en/terms.html`, `en/delete-account.html` | Versions anglaises, liées depuis les pages françaises | Lien mort pour les usagers anglophones |
| `index.html` (la racine `/`) | Fiche App Store (assistance et marketing), fiche Play (site web), promotion | La fiche pointe vers une page vide |
| `.well-known/apple-app-site-association` **et** `.nojekyll` | Remplissage automatique des mots de passe sur iPhone (`webcredentials:cycloapp.ca` dans `app.json`) | Sans `.nojekyll`, GitHub Pages ne sert plus les dossiers qui commencent par un point : l'AASA disparaît |
| `.well-known/security.txt` | Personnes qui signalent une faille | Rien dans l'app ; mais le champ `Expires` (2027-12-23) est à repousser avant cette date |
| `edition/trajets-hiver.html` (+ `.css`, `.js`, `vendor/`) | Liens d'édition des trajets d'hiver distribués aux responsables | Les clés d'édition ne mènent plus nulle part |
| `confirmer-adresse.html` | Lien du courriel « Confirmez votre adresse » (fonction Supabase `inscription-arrondissement`), valide 7 jours | La personne qui inscrit son arrondissement ne peut plus confirmer son adresse |
| `inscription.html` | Bas de l'accueil (`index.html`) ; lien « Remplissez de nouveau le formulaire » de `confirmer-adresse.html` ; liens partagés aux arrondissements | Les responsables tombent sur une page 404 |
| `CNAME` | Le domaine lui-même | Le site quitte `cycloapp.ca` |

## Ce qui ne vit pas dans ce dépôt, avec la même règle

| Quoi | Qui en dépend | La règle |
|---|---|---|
| L'invitation Discord `discord.gg/Rarg3gYZT8` | Bouton Discord de l'app, depuis la 1.4.0 (iOS build 33, Android 13) | Ne jamais la supprimer ni la remplacer : elle est sans expiration, et une nouvelle invitation ne réparerait pas les builds publiés |
| L'adresse `contact@cycloapp.ca` | Écran « Renvoyer la confirmation » de l'app depuis la 1.4.2 ; fiche Play ; `security.txt` ; fonctions `demande-invitation` et `inscription-arrondissement` | Garder son routage chez Cloudflare (Email Routing) |
| L'expéditeur `noreply@cycloapp.ca` | Courriels d'Auth et des fonctions, envoyés par Resend | Garder les enregistrements DNS de Resend (SPF, DKIM) chez Cloudflare |

## Ajouter une adresse

Quand l'app, une fiche de store ou une fonction Supabase se met à ouvrir une nouvelle page du site,
ajouter une ligne au tableau ci-dessus dans le même envoi. Pour vérifier ce que les builds publiés
ouvrent vraiment, depuis le dépôt de l'app :

```sh
for t in $(git tag | grep -E '^(ios|android)-v'); do
  git grep -h -o -E 'https?://cycloapp\.ca/[A-Za-z0-9._/-]*|discord\.gg/[A-Za-z0-9]+|[a-z]+@cycloapp\.ca' "$t" -- screens lib App.tsx
done | sort | uniq -c
```
