# The Shrinking Basket

Site one page de data storytelling : les ménages britanniques achètent moins de nourriture au supermarché, mais dépensent de plus en plus en restauration. Deux graphiques interactifs (Chart.js), animés avec GSAP, construits à partir des données officielles du Defra.

🔗 **Démo : [the-shrinking-basket.vercel.app](https://the-shrinking-basket.vercel.app/)**

![HTML5](https://img.shields.io/badge/HTML5-e34f26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572b6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-ff6384?logo=chartdotjs&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88ce02?logo=greensock&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel&logoColor=white)

---

## Contexte

Projet réalisé pour la **SAÉ 303-2** du BUT MMI (IUT Clermont Auvergne, Le Puy-en-Velay). Le brief : choisir un journal anglophone, reprendre ses codes éditoriaux (ici *The Guardian*) et produire un site one page dont le cœur est une **visualisation de données animée**.

Contraintes techniques du sujet :
- un site one page, adapté à l'identité éditoriale du journal ;
- un graphique animé (Chart.js) ou une carte (Leaflet) ;
- des données réelles, issues de fichiers publics, nettoyées et synthétisées.

### Pourquoi ces choix

- **Chart.js plutôt que Leaflet** : les données du Defra sont des séries temporelles et des comparaisons par catégorie à l'échelle du Royaume-Uni. Il n'y a pas de dimension géographique à cartographier, donc un graphique est plus pertinent qu'une carte.
- **GSAP en plus de Chart.js** : l'animation native de Chart.js est limitée. GSAP apporte un contrôle fin (durée, easing, rejeu, déclenchement au scroll) et sert aussi pour les compteurs, l'apparition des blocs et la barre de progression.
- **JavaScript vanilla, sans build** : le site est une page unique avec un seul script. Un bundler ou un framework front aurait ajouté de la complexité sans bénéfice ici. Le site se déploie tel quel sur Vercel.
- **Bibliothèques en local (`js/vendor/`)** : pas de dépendance à un CDN au runtime, le site fonctionne même si un CDN est bloqué ou indisponible.

## Fonctionnalités

**Figure 1 : dépenses à la maison vs au restaurant**
- Barres empilées par année (FYE 2022 à FYE 2025), en termes réels (ajustées de l'inflation).
- Bascule entre « livres par semaine » et « part du total en % ».

**Figure 2 : évolution des achats par groupe d'aliments**
- Barres horizontales de la variation en % entre une année de départ et FYE 2025.
- Contrôles : année de comparaison (2021, 2022, 2024), filtre aliments / boissons, tri (plus forte baisse, plus forte hausse, A à Z), focus sur un groupe.
- Clic sur une barre : les autres s'estompent et un panneau affiche la quantité par personne et par semaine, avec compteur animé.
- Bouton « Replay animation » et rejeu automatique à l'arrivée sur la figure.
- Tableau HTML équivalent, repliable, pour l'accessibilité.

**Page**
- Barre de progression de lecture liée au scroll.
- Compteurs animés sur les chiffres clés.
- Apparition au scroll des blocs de contenu.

## Stack

| Rôle | Outil |
|---|---|
| Structure / style / logique | HTML5, CSS3, JavaScript (ES6+, sans framework) |
| Graphiques | [Chart.js](https://www.chartjs.org/) |
| Animations | [GSAP](https://gsap.com/) + plugin ScrollTrigger |
| Données | Fichiers JSON locaux |
| Typographie | Hanken Grotesk (Google Fonts) |
| Hébergement | Vercel (site statique) |

## Structure du projet

```
.
├── index.html            # Contenu de la page et structure sémantique
├── css/
│   └── style.css         # Design system, mise en page, effets visuels
├── js/
│   ├── scripts.js        # Toute la logique (données, graphiques, animations)
│   └── vendor/           # chart.umd.min.js, gsap.min.js, ScrollTrigger.min.js
├── data/
│   ├── expenditure.json  # Figure 1 : dépenses maison / restauration
│   └── food-groups.json  # Figure 2 : quantités achetées par groupe d'aliments
└── img/                  # Image de fond et logo
```

## Comment ça marche

### Flux de données

Au chargement, `scripts.js` récupère les deux JSON en parallèle, puis initialise tout :

```js
Promise.all([fetch('data/food-groups.json'), fetch('data/expenditure.json')])
  .then((r) => Promise.all(r.map((x) => x.json())))
  .then(([g, e]) => { groups = g.groups; years = g.years; spendData = e; init(); });
```

Le script est enveloppé dans une IIFE en mode strict : aucune variable ne fuit dans le scope global. Si Chart.js ou GSAP ne sont pas chargés, ou si le `fetch` échoue (par exemple en ouvrant le fichier en `file://`), un message d'erreur accessible (`role="alert"`) s'affiche au lieu d'une page cassée.

### État centralisé et recalcul des données

Les choix de l'utilisateur sont stockés dans un seul objet :

```js
const state = { base: 2022, type: 'all', sort: 'fall', selected: '', t: 1 };
```

La fonction `rows()` est pure : à partir de `state`, elle filtre les groupes, calcule la variation `(v1 - v0) / v0 * 100` et applique le tri choisi (les trois tris sont stockés dans un objet de comparateurs plutôt que dans un `if / else`). `refresh()` relance ensuite le calcul, met à jour le graphique et reconstruit le tableau HTML.

### GSAP pilote les données, Chart.js dessine

C'est le choix technique central du projet. Plutôt que d'utiliser l'animation interne de Chart.js, GSAP anime une valeur `state.t` de 0 à 1. À chaque image, les données du graphique sont multipliées par `t`, puis le graphique est redessiné sans animation :

```js
function replay() {
  gsap.killTweensOf(state);
  state.t = 0;
  gsap.to(state, { t: 1, duration: 1.8, ease: 'power2.out',
    onUpdate: () => { fillData(); chartGroups.update('none'); } });
}
```

Les barres « poussent » depuis zéro avec un contrôle total sur la durée et l'easing, et l'animation est rejouable à la demande ou déclenchée par ScrollTrigger quand la figure entre dans le viewport.

### Mise en évidence d'une barre

Le `backgroundColor` du dataset est une **fonction** : Chart.js l'appelle pour chaque barre. Si un groupe est sélectionné, les autres reçoivent un canal alpha (`+ '55'`) et deviennent translucides. Le graphique utilise deux datasets (« Bought less » et « Bought more ») empilés sur le même axe, ce qui permet de colorer différemment les baisses et les hausses sans logique supplémentaire.

### Interactions

- **Délégation d'événements** : un seul écouteur `change` sur le formulaire gère tous les champs (via `e.target.name`), et un seul écouteur `click` sur la figure 1 gère ses boutons (via `closest('[data-mode]')`).
- **Compteur du panneau de détail** : GSAP anime directement une propriété d'un objet JS (`{ v: 0 }`) et `onUpdate` écrit la valeur dans le DOM.
- **Compteurs des chiffres clés** : tout élément avec `data-count`, `data-dec`, `data-prefix` et `data-suffix` est animé automatiquement par ScrollTrigger, une seule fois (`once: true`).

### Accessibilité

- Lien d'évitement « Skip to article », landmarks et `aria-label` sur la navigation.
- Graphiques `<canvas>` avec `role="img"` et un `aria-label` **régénéré dynamiquement** à chaque changement de filtre (année de base et groupe ayant le plus baissé).
- Tableau de données équivalent dans un `<details>`.
- `aria-pressed` sur les boutons de la figure 1, `aria-live="polite"` sur le panneau de détail.
- Respect de `prefers-reduced-motion` : animations Chart.js et GSAP désactivées, valeurs finales affichées directement.

### CSS

- Design tokens en **custom properties** (`--bg`, `--lime`, `--forest`, `--r`…).
- Titres et espacements fluides avec `clamp()`.
- Effet « verre » des cartes : `backdrop-filter`, dégradés et `box-shadow` inset.
- Grain de texture généré en **SVG inline** (`feTurbulence`) dans un data URI, sans image supplémentaire.
- Halo vert derrière les cartes avec `mask-image` en dégradé.
- Grille « bento » pour l'agencement des figures et blocs de texte, responsive avec des breakpoints à 760 px.

## Données

| Fichier | Source | Contenu |
|---|---|---|
| `data/expenditure.json` | Defra, *Family Food FYE 2025*, Table 1.1 | Dépenses en £ par personne et par semaine, en termes réels (indice CPIH) |
| `data/food-groups.json` | Defra, fichier `UKHHcons` (Household_quantity) | Quantités achetées par personne et par semaine, par groupe d'aliments, de 2021 à 2025 |

Les JSON ont été produits à partir des fichiers Defra (tableurs `.ods`) en ne gardant que les séries utiles. Les pourcentages de variation ne sont pas stockés : ils sont calculés côté client à partir des valeurs.

## Lancer en local

Le projet n'a pas d'étape de build, mais `fetch()` est bloqué en `file://`. Il faut donc servir le dossier avec un serveur local :

```bash
git clone https://github.com/aaronALT9/SAE302-2.git
cd SAE302-2

# Au choix
python3 -m http.server 8000
# ou
npx serve .
```

Puis ouvrir `http://localhost:8000`.

## Déploiement

Site statique déployé sur **Vercel**, connecté au dépôt GitHub : chaque `push` sur la branche principale redéploie le site. Aucune configuration particulière n'est nécessaire.

## Limites et pistes d'amélioration

- Les chiffres clés du haut de page sont écrits en dur dans le HTML (`data-count`) : ils pourraient être calculés depuis les JSON pour rester cohérents avec les données.
- Les bornes de l'axe de la figure 2 sont fixes (-40 % à +20 %) : à rendre dynamiques si les données changent.
- Les noms de groupes sont injectés avec `innerHTML` : sans risque ici car les données sont locales et maîtrisées, mais à échapper si elles venaient d'une source externe.
- Pas de tests automatisés ni de minification du CSS et du JS.

## Crédits

- Données : Defra, *Family Food FYE 2025*, publiées sous [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
- Direction artistique : inspirée du projet Behance [Digital Habits Annual Report 25](https://www.behance.net/gallery/258567329/Digital-Habits-Annual-Report-25).
- Logo et codes éditoriaux : *The Guardian* (usage pédagogique uniquement).

## Auteur

**Aaron**, étudiant en BUT MMI, IUT Clermont Auvergne (Le Puy-en-Velay).
GitHub : [@aaronALT9](https://github.com/aaronALT9)
