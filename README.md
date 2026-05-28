# Go2Fly — site vitrine (maquette)

Maquette personnalisée pour **Go2Fly** (parapente, Doussard / lac d'Annecy), réalisée par
Lucas Legrand. One-pager statique HTML/CSS/JS, hébergeable gratuitement sur **GitHub Pages**.

## Déployer sur GitHub Pages
1. Pousser ce repo sur GitHub (commandes ci-dessous).
2. `Settings → Pages → Source : Deploy from a branch → main / (root)`.
3. URL : `https://pouetpouets.github.io/parapente-go2fly/` — le fichier `.nojekyll` est déjà présent.

## ⚠️ À finaliser avant d'envoyer l'URL au prospect
- [x] **Note Google** — badge réglé sur les vrais chiffres : **5,0 / 280 avis**.
- [ ] **Textes d'avis** — les 6 cartes d'avis sont encore de la démo (Google bloque l'extraction
      des textes). À remplacer par 6 vrais avis copiés depuis la fiche Google Business.
- [ ] **Tarifs** — aucun prix public trouvé : valider/corriger `90 / 140 / 180 €` (standards Annecy).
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
Nom · ville (Doussard) · tél `06 51 87 98 55` · email `alex_ciuhandu@yahoo.com` ·
adresse (Camping La Nublière, Doussard) · Facebook · agrément EFVL/CEFVL.

## Aperçu local
Ouvrir `index.html`, ou servir le dossier : `python3 -m http.server` puis http://localhost:8000.
