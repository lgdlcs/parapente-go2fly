# Go2Fly — site vitrine (maquette)

Maquette personnalisée pour **Go2Fly** — **école SIV & pilotage parapente** à Doussard / lac
d'Annecy (cible : pilotes brevetés, pas de baptême touristique). Réalisée par **alt-tab studio**.
One-pager statique HTML/CSS/JS, hébergeable gratuitement sur **GitHub Pages**.

## Déployer sur GitHub Pages
1. Pousser ce repo sur GitHub (commandes ci-dessous).
2. `Settings → Pages → Source : Deploy from a branch → main / (root)`.
3. URL : `https://pouetpouets.github.io/parapente-go2fly/` — le fichier `.nojekyll` est déjà présent.

## ⚠️ À finaliser avant d'envoyer l'URL au prospect
- [x] **Note Google** — badge réglé sur les vrais chiffres : **5,0 / 280 avis**.
- [ ] **Textes d'avis** — les 6 cartes sont de la démo, réécrites en ton SIV/progression (Google
      bloque l'extraction des vrais textes). À remplacer par 6 vrais avis de la fiche Google.
- [ ] **Tarifs** — aucun prix public trouvé : valider/corriger les prix de stages SIV
      (`360 / 540 / 190 €`, plausibles Annecy).
- [x] **Formulaire** — endpoint Formspree branché (`formspree.io/f/xnjrlebb`). Les messages
      arrivent par email ; le champ caché `prospect` identifie la maquette source.
- [ ] **Analytics** — créer un compte GoatCounter et remplacer `demo.goatcounter.com` dans
      `index.html`, ou supprimer le bloc `<script ... goatcounter>`.
- [x] **URL** — `SITE_URL` réglé sur `pouetpouets.github.io/parapente-go2fly` (canonical + og).
- [ ] **Photos** (optionnel mais conseillé) — remplacer les photos de secours (sous licence CC,
      voir `images/CREDITS.md`) par celles de Go2Fly, en gardant les mêmes noms de fichiers.
- [ ] **WhatsApp** — vérifier que le `06 51 87 98 55` est bien sur WhatsApp ; sinon basculer le
      bouton flottant en mode appel (bloc commenté en bas d'`index.html`).

## Données réelles déjà intégrées (scrapées)
Nom · ville (Doussard) · **métier réel = école SIV/pilotage** (catégorie Google + go2fly.fr) ·
note **5,0 / 280** Google · tél `06 51 87 98 55` · email `alex_ciuhandu@yahoo.com` ·
adresse (Camping La Nublière, Doussard) · Facebook · agrément EFVL/CEFVL.

## Aperçu local
Ouvrir `index.html`, ou servir le dossier : `python3 -m http.server` puis http://localhost:8000.
