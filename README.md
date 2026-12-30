# Mini-boutique React (Atelier 2)

Application de mini-boutique développée avec **React**, **TypeScript** et **Vite**.

## Fonctionnalités
- Affichage du catalogue de produits avec gestion des stocks (« Épuisé ») et formatage des prix en F CFA.
- Recherche en temps réel par nom de produit et filtrage par catégorie.
- Gestion complète du panier (ajout d'articles, suppression d'une ligne, compteur global dans l'en-tête et calcul automatique du total).

## Architecture des composants
- `App.tsx` : gestion des états globaux (`panier`, `recherche`, `categorie`) et coordination des composants.
- `Entete.tsx` : barre de navigation affichant le titre et le nombre total d'articles dans le panier.
- `BarreFiltres.tsx` : champ de recherche et sélecteur de catégorie.
- `Catalogue.tsx` : grille d'affichage des produits filtrés.
- `CarteProduit.tsx` : carte individuelle d'un produit avec bouton d'ajout.
- `Panier.tsx` : récapitulatif des articles sélectionnés, suppression et montant total.

## Installation et exécution
```bash
npm install      # Installer les dépendances
npm run dev      # Lancer le serveur de développement
npm run build    # Compiler l'application pour la production
```

