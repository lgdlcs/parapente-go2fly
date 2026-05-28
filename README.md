# Go2Fly — site vitrine (maquette)

Maquette personnalisée pour **Go2Fly** (parapente, Doussard / lac d'Annecy), réalisée par
Lucas Legrand. One-pager statique HTML/CSS/JS, hébergeable gratuitement sur **GitHub Pages**.

## Déployer sur GitHub Pages
1. Pousser ce repo sur GitHub (commandes ci-dessous).
2. `Settings → Pages → Source : Deploy from a branch → main / (root)`.
3. URL : `https://<USER>.github.io/parapente-go2fly/` — le fichier `.nojekyll` est déjà présent.

## ⚠️ À finaliser avant d'envoyer l'URL au prospect
- [ ] **Avis & note Google** — remplacer les 6 avis et le badge « 4.9 / 128 » (valeurs de démo
      réalistes) par les vrais, depuis la fiche Google Business de Go2Fly.
- [ ] **Tarifs** — valider/corriger les prix `90 / 140 / 180 €` (standards Annecy de démo).
- [ ] **Formulaire** — créer un endpoint Formspree et remplacer `formspree.io/f/demo` dans
      `index.html` (sans ça, le formulaire affiche une erreur à l'envoi).
- [ ] **Analytics** — créer un compte GoatCounter et remplacer `demo.goatcounter.com` dans
      `index.html`, ou supprimer le bloc `<script ... goatcounter>`.
- [ ] **URL** — mettre ton vrai pseudo GitHub dans `SITE_URL` (`<link rel="canonical">` +
      `og:image`), actuellement `lucas-legrand`.
- [ ] **Photos** (optionnel mais conseillé) — remplacer les photos de secours (sous licence CC,
      voir `images/CREDITS.md`) par celles de Go2Fly, en gardant les mêmes noms de fichiers.
- [ ] **WhatsApp** — vérifier que le `06 51 87 98 55` est bien sur WhatsApp ; sinon basculer le
      bouton flottant en mode appel (bloc commenté en bas d'`index.html`).

## Données réelles déjà intégrées (scrapées)
Nom · ville (Doussard) · tél `06 51 87 98 55` · email `alex_ciuhandu@yahoo.com` ·
adresse (Camping La Nublière, Doussard) · Facebook · agrément EFVL/CEFVL.

## Aperçu local
Ouvrir `index.html`, ou servir le dossier : `python3 -m http.server` puis http://localhost:8000.
