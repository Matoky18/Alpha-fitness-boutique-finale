# AlphaFitness — Boutique e-commerce

Prototype frontend d'une boutique en ligne d'équipements sportifs, permettant de découvrir des produits et de simuler un parcours d'achat.

## Démonstration

[Voir le site en ligne](https://alpha-fitness-boutique-finale.vercel.app/)

## Prérequis et installation

- Git
- Node.js 22.12+ (ou une version compatible avec Vite 7)
- npm

```bash
git clone https://github.com/Matoky18/Alpha-fitness-boutique-finale.git
cd Alpha-fitness-boutique-finale
npm ci
npm run dev
```

Ouvrir l'adresse locale affichée par Vite dans le terminal.

Pour générer une version de production :

```bash
npm run build
npm run preview
```

## Utilisation

1. Parcourir les catégories : musculation, cardio, vêtements, accessoires et nutrition.
2. Rechercher un produit par son nom ou filtrer et trier les produits par prix.
3. Consulter les détails d'un produit et l'ajouter aux favoris ou au panier.
4. Modifier les quantités du panier et consulter le montant total.
5. Explorer le parcours de commande et les interfaces de paiement.

## Technologies utilisées

- React 19 — composants et interfaces utilisateur.
- JavaScript et CSS — logique et mise en page.
- React Router — navigation côté client.
- Context API — partage des données produits, du panier et des favoris.
- Vite — environnement de développement et compilation.
- GSAP, rc-slider et Font Awesome — bibliothèques déclarées dans le projet.

## Structure du projet

| Fichier ou dossier | Rôle |
| --- | --- |
| `src/App.jsx` | Configuration des routes |
| `src/main.jsx` | Point d'entrée et assemblage des providers |
| `src/components/` | Pages et composants de l'interface |
| `src/assets/Context/` | Catalogue local et gestion des états partagés |
| `src/assets/Context/DataProduit.js` | Données produits locales |
| `public/` | Ressources publiques |
| `scripts/` | Outils de préparation des images produits |

## Statut et limites actuelles

Ce dépôt contient une démonstration frontend d'AlphaFitness. Le catalogue utilise des données locales ; le panier et les favoris sont conservés dans l'état React et ne persistent pas après un rechargement.

Les interfaces de connexion, de livraison et de paiement sont des simulations : elles ne réalisent ni authentification, ni transaction, ni enregistrement réel de commande. Ne pas saisir de véritables coordonnées bancaires dans la démonstration.

## Backend — En cours de développement

Le backend d'AlphaFitness est actuellement en cours de développement avec Node.js, Express et PostgreSQL. Son intégration au frontend n'est pas encore réalisée.

[Consulter le dépôt GitHub du backend — alphafitness-backend](https://github.com/Matoky18/alphafitness-backend).

## Licence

Aucune licence open source n'est actuellement déclarée dans ce dépôt.
