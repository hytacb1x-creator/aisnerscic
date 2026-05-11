# Aisnerscic — Site web officiel

> Reprenons la main sur l'énergie.

Site web de la SCIC Aisnerscic, société coopérative d'intérêt collectif à capital variable, accompagnant les entreprises du sud de l'Aisne dans leur transition énergétique.

🌐 **Site en ligne** : à venir
📍 **Siège** : 16 avenue de l'Europe, 02400 Château-Thierry

---

## 📋 Aperçu

Site web statique de 14 pages présentant Aisnerscic, ses coopérateurs fondateurs, ses six solutions énergie et son territoire d'intervention. Aucune dépendance, aucune build chain : ouvrez `index.html` dans un navigateur, c'est tout.

### Stack technique

- **HTML5** sémantique
- **CSS3** moderne (variables, grid, flexbox)
- **JavaScript** vanilla (interactions légères)
- **SVG** pour toutes les illustrations (légèreté maximale, rendu net en toute résolution)
- **Google Fonts** : Fraunces, Inter Tight, JetBrains Mono

Aucun framework, aucune dépendance npm, aucun bundler.

---

## 🗂 Structure

```
aisnerscic-site/
├── index.html                      # Page d'accueil
├── css/
│   └── style.css                   # Design system complet
├── js/
│   └── main.js                     # Interactions
├── assets/
│   └── images/                     # Photos / illustrations SVG
│       ├── hero-energie.svg
│       ├── solaire-toiture.svg
│       ├── cooperateurs.svg
│       ├── industrie.svg
│       ├── territoire-aisne.svg
│       ├── equipe-atelier.svg
│       └── reseau-electrique.svg
├── pages/
│   ├── qui-sommes-nous.html        # La SCIC (mission, gouvernance)
│   ├── cooperateurs.html           # Les 8 coopérateurs fondateurs
│   ├── solutions.html              # Les 6 solutions énergie
│   ├── devenir-cooperateur.html    # Pourquoi + comment adhérer
│   ├── ressources.html             # Blog / ressources
│   ├── territoire.html             # Aisne / Hauts-de-France / France
│   ├── contact.html                # Formulaire de contact
│   └── mentions-legales.html       # Mentions légales + confidentialité
└── README.md
```

**Total : 14 pages** (1 accueil + 8 pages internes + 1 mention légale + ressources éventuellement enrichies plus tard).

---

## 🎨 Identité visuelle

**Couleurs**
- Bleu marine `#1B3A5C` (primaire)
- Orange `#F39200` (accent)
- Vert `#8BC34A` (renforcement coopératif)
- Bleu clair `#4FC3F7` (secondaire)

**Typographie**
- `Fraunces` (display, serif éditorial)
- `Inter Tight` (corps, sans-serif)
- `JetBrains Mono` (chiffres et tags)

**Direction artistique** : industrielle-éditoriale raffinée, motifs hexagonaux discrets, grille asymétrique. Mise en avant des photos via bandeaux pleine largeur et cards avec image.

---

## 🚀 Déploiement

### Option 1 : Ouverture locale
Téléchargez le repo, double-cliquez sur `index.html`. Aucune installation requise.

### Option 2 : Hébergement statique
Compatible avec tous les hébergeurs statiques :
- **GitHub Pages** : activez Pages dans les Settings du repo, branche `main`
- **Netlify** : drag & drop du dossier sur netlify.com/drop, ou connexion du repo
- **Vercel** : `vercel deploy` ou connexion du repo
- **OVH / hébergeur classique** : upload FTP

### Option 3 : GitHub Pages (recommandé)
```bash
# Initialiser le repo
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<votre-org>/aisnerscic.git
git push -u origin main

# Activer GitHub Pages : Settings > Pages > Source : main > Save
```

---

## 🖼 À propos des images

Les illustrations actuelles sont des **SVG vectoriels créés sur mesure** dans la charte graphique Aisnerscic. Elles présentent plusieurs avantages :

- **Légèreté maximale** : ~5-10 ko par image vs 200-500 ko pour des JPG haute résolution
- **Net en toute résolution** : aucun crénelage, optimisé pour les écrans 4K/Retina
- **Charte respectée** : couleurs intégrées dans le code, modifiables d'un seul coup
- **Aucune dépendance externe** : tout est embarqué dans le repo

### Pour remplacer par des photos réelles

Si vous souhaitez utiliser de vraies photos plutôt que les SVG, remplacez simplement les fichiers dans `assets/images/` en gardant les mêmes noms de fichier (avec extension `.jpg` ou `.webp`), puis mettez à jour les références dans les pages HTML (changez `.svg` en `.jpg`/`.webp`).

**Recommandations photo** :
- Format : JPG progressif ou WebP, qualité 80-85
- Dimensions hero : 1600 × 1000 px
- Dimensions cards : 800 × 500 px
- Dimensions banners : 1600 × 600 px
- Ratio : respecter le 4/5 pour le hero, le 16/9 pour les autres

**Sources photos professionnelles** : Unsplash, Pexels (libre), Adobe Stock (payant), photographes locaux Picardie/Aisne.

---

## 📝 Personnalisation

### Modifier les couleurs
Toutes les couleurs sont des variables CSS définies en haut de `css/style.css` (section `:root`). Modifiez-les en un seul endroit, l'ensemble du site est mis à jour.

### Modifier les contenus
Les contenus sont en HTML pur, directement éditables sans outil. Cherchez le texte dans le fichier concerné et modifiez-le.

### Ajouter une page
1. Dupliquez `pages/qui-sommes-nous.html` comme template
2. Renommez le fichier
3. Modifiez le titre, la description, le contenu
4. Ajoutez le lien dans le menu de navigation et le footer (sur toutes les pages)

---

## 📋 Liste des 14 pages prévues

| # | Page | Statut |
|---|------|--------|
| 1 | `index.html` (Accueil) | ✅ Créée |
| 2 | `pages/qui-sommes-nous.html` | ✅ Créée |
| 3 | `pages/cooperateurs.html` | ✅ Créée |
| 4 | `pages/solutions.html` | ⏳ À venir |
| 5 | `pages/devenir-cooperateur.html` | ⏳ À venir |
| 6 | `pages/ressources.html` | ⏳ À venir |
| 7 | `pages/territoire.html` | ⏳ À venir |
| 8 | `pages/contact.html` | ⏳ À venir |
| 9 | `pages/mentions-legales.html` | ⏳ À venir |
| 10-14 | Pages additionnelles selon vos besoins | ⏳ À définir |

---

## 📞 Contact

**Aisnerscic**
16 avenue de l'Europe, 02400 Château-Thierry
📞 07 54 35 03 99
📧 f.guidez@mavid-conseils.fr

---

## ⚖️ Licence

© 2024 Aisnerscic SAS — Tous droits réservés.
Code source du site disponible sous licence MIT (cf. [LICENSE](LICENSE)).
