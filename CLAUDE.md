# Projet : site vitrine MGA Auto

Site internet simple pour un ami garagiste (garage "MGA Auto").
Je (Mustafa) le développe moi-même. Réponds en français.

## Objectif
- Site vitrine uniquement : présentation du garage, coordonnées + contact, Google Maps, exemples de prestations.
- Pas de paiement, pas de prise de rendez-vous en ligne pour l'instant.
- Le contenu et la structure ne sont pas définitifs : on ajoutera / modifiera des sections au fil du temps.

## Choix techniques
- HTML + CSS purs, une seule page avec des sections (+ un peu de JS si besoin). Pas de framework, pas de build.
- Fichiers : `index.html`, `style.css`, dossier `images/` (à créer), `mentions-legales.html` (à créer, obligatoire avant la mise en ligne).
- Couleurs et réglages centralisés dans les variables CSS `:root` de `style.css`.
- Prestations = blocs `<article class="card">` dupliquables ; la grille s'adapte toute seule.
- Carte : iframe Google Maps `https://www.google.com/maps?q=ADRESSE&output=embed` (pas de clé API).
- Contact : liens `tel:` et `mailto:`, horaires. Pas de backend.
- Doit rester responsive (la plupart des visiteurs sont sur mobile). Photos compressées (~200–300 Ko max).
- Test local : extension VS Code Live Server ou `python -m http.server 8000`.

## Hébergement et domaine (plus tard)
- Hébergement prévu : Cloudflare Pages (gratuit, usage commercial autorisé) — GitHub Pages en alternative. Éviter Vercel Hobby (non commercial).
- Domaine visé : `mgaauto.fr` (à acheter plus tard, ~7–10 €/an, OVH / BookMyName / Cloudflare Registrar). À enregistrer au nom du garage, pas au mien.
- Penser aussi à la fiche Google Business Profile du garage.

## À faire
- Infos du garage : MGA (Mon Garage Auto), 8 rue du 8 Mai 1945, 60290 Laigneville, 06 67 36 23 73. Horaires : lun–ven 9h–18h30, sam 9h–13h30, dim fermé (déjà dans `index.html`).
- Reste à remplacer : texte de présentation `[...]`, e-mail (`contact@exemple.fr`).
- Ajouter les vraies photos.
- Créer `mentions-legales.html` (raison sociale, SIRET, adresse, hébergeur).
