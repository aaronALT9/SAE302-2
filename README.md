# The Shrinking Basket

Site one page de data visualisation réalisé dans le cadre de la **SAÉ 303-2** du BUT MMI (IUT Clermont Auvergne, site du Puy-en-Velay).

🔗 **Site en ligne : [the-shrinking-basket.vercel.app](https://the-shrinking-basket.vercel.app/)**

---

## À propos

*The Shrinking Basket* est un site one page conçu pour un journal anglophone. Il met en scène l'évolution des dépenses et de la consommation des ménages britanniques à partir de données officielles, avec un graphique animé comme élément central.

Le projet suit une logique de storytelling en entonnoir : **surprendre, prouver, nuancer, inviter**.

## Fonctionnalités

- Site one page responsive
- Visualisation de données animée avec **Chart.js** *(à adapter si Leaflet est utilisé)*
- Direction artistique inspirée du projet Behance [Digital Habits Annual Report 25](https://www.behance.net/gallery/258567329/Digital-Habits-Annual-Report-25)
- Ton et codes éditoriaux d'un journal anglophone
- Déploiement continu sur Vercel

## Technologies

| Domaine | Outils |
|---|---|
| Framework JS | *[à compléter : ex. Vue, React, Svelte…]* |
| Visualisation | Chart.js |
| Maquettes | Figma |
| Hébergement | Vercel |
| Versionnement | Git / GitHub |

## Données

Les statistiques proviennent de trois fichiers publiés par le **Defra** (Department for Environment, Food & Rural Affairs, Royaume-Uni) :

- `UKExp`
- `UKHHcons`
- `UKEOCons`

Seules les données utiles ont été retenues. Elles ont été regroupées dans un fichier de synthèse (tableur avec formules et calculs visibles), fourni en annexe du document de démarche.

## Installation en local

```bash
# Cloner le dépôt
git clone https://github.com/aaronALT9/SAE302-2.git
cd SAE302-2

# Installer les dépendances
npm install

# Lancer le serveur de développement
npm run dev
```

> Adapte les commandes à ton projet (`npm run dev`, `npm start`, etc.) selon le framework utilisé.

## Structure du projet

```
SAE302-2/
├── public/          # Images et ressources statiques
├── src/             # Code source (composants, styles, scripts)
├── package.json
└── README.md
```

> À ajuster selon l'arborescence réelle du dépôt.

## Livrables associés

- Document de démarche (avec annexes : tableur de synthèse, wireframes, parcours utilisateur)
- Maquettes Figma (zoning, wireframe annoté, maquette HD, UI kit)
- Carrousel Instagram de 6 visuels

## Contexte pédagogique

Projet réalisé en BUT Métiers du Multimédia et de l'Internet (MMI), SAÉ 303-2 : création d'un site one page avec framework JS et intégration d'un graphique animé ou d'une carte géographique.

## Auteur

**Aaron**, étudiant en BUT MMI, IUT Clermont Auvergne (Le Puy-en-Velay)

GitHub : [@aaronALT9](https://github.com/aaronALT9)

## Licence

Projet pédagogique. Les données appartiennent à leurs producteurs respectifs (Defra) et la direction artistique s'inspire du travail cité ci-dessus.
