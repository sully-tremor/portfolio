# Portfolio — Sullyvan Tremor

Site vitrine de **Sullyvan Tremor**, développeur full stack freelance basé à Toulouse.

🌐 **En ligne :** https://sully-tremor.github.io/portfolio/
📅 **Prendre rendez-vous :** https://calendly.com/tremor-sullyvan-pro
💼 **LinkedIn :** https://www.linkedin.com/in/sullyvan-tremor

---

## Contenu du site

Une seule page, organisée en sections :

| Section | Contenu |
|---|---|
| Accroche | Présentation, disponibilité, boutons Calendly et CV |
| Faisons connaissance | Profil, façon de travailler, chiffres clés |
| Ce que je fais pour vous | Expertises : cloud serverless, front-end, back-end, qualité, POC / IoT / IA |
| Mon parcours | Missions de 2020 à 2026, avec le détail de chaque contribution |
| Certifications & formation | AWS, Google Cloud, Master et licences |
| Questions fréquentes | Type de missions, travail à distance, stack, missions courtes, prise de contact |
| Contact | Calendly, CV, formulaire « M'écrire », copie de l'adresse e-mail |
| Pied de page | Carrousel « Ils m'ont fait confiance », liens LinkedIn et GitHub |

### Fonctionnalités

- **Mode jour / nuit** : suit le réglage de l'appareil, avec un bouton pour basculer (choix mémorisé).
- **Réseau animé** en fond d'accroche, coupé si le visiteur a activé « réduire les animations ».
- **Carrousel de logos** clients en défilement continu, en pause au survol.
- **Formulaire de contact** : ouvre la messagerie du visiteur avec un message prérempli (pas de serveur).
- **Responsive** : ordinateur, tablette et mobile.

## Structure du dépôt

```
.
├── index.html            # Le site (HTML, CSS et JS dans un seul fichier)
├── portrait.jpg          # Photo de l'accroche
├── cv.pdf                # CV téléchargeable
├── badge-aws.png         # Badges de certification
├── badge-gcp.png
├── logo-*.png            # Logos clients du carrousel
├── signature/            # Images de la signature e-mail (voir plus bas)
└── .nojekyll             # Sert les fichiers tels quels sur GitHub Pages
```

## Technique

- HTML, CSS et JavaScript **sans framework ni étape de build**.
- Polices **Poppins** et **Inter** (Google Fonts).
- Hébergement **GitHub Pages**, depuis la branche `main`, dossier racine.

## Lancer en local

Aucune installation n'est nécessaire :

```bash
git clone https://github.com/sully-tremor/portfolio.git
cd portfolio
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

Ouvrir directement `index.html` dans le navigateur fonctionne aussi.

## Mettre le site à jour

1. Modifier `index.html` (ou remplacer une image, le CV…).
2. Commit et push sur `main`.
3. GitHub Pages republie automatiquement en une à deux minutes.

Les missions et les expertises sont décrites dans des tableaux JavaScript (`xp` et `skills`) en bas de `index.html` : ajouter une mission revient à ajouter un objet à `xp`.

## Signature e-mail

Le dossier `signature/` héberge les images utilisées par la signature Gmail. Elles doivent rester accessibles publiquement : **ne pas les renommer ni les supprimer**, sinon les images des e-mails déjà envoyés ne s'afficheront plus.

| Fichier | Usage |
|---|---|
| `photo.jpg` | Photo ronde de la signature |
| `linkedin.png`, `github.png` | Icônes des réseaux |
| `calendrier.png` | Icône du bouton « Un créneau pour échanger » |
| `bandeau-anime.gif` | Bandeau animé actuel |
| `bandeau-v2.jpg`, `bandeau.jpg` | Anciens bandeaux, conservés pour les e-mails déjà envoyés |

Les images sont appelées via `https://raw.githubusercontent.com/sully-tremor/portfolio/main/signature/<fichier>`.

---

© 2027 Sullyvan Tremor
