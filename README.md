<div align="center">

  # RecipeMaster

  **Une application web pour consulter, créer et garder ses recettes de cuisine.**

  ![SvelteKit](https://img.shields.io/badge/SvelteKit-FF3E00?style=flat-square&logo=svelte&logoColor=white)
  ![Svelte 5](https://img.shields.io/badge/Svelte_5-FF3E00?style=flat-square&logo=svelte&logoColor=white)
  ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
  ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
  ![JSON Server](https://img.shields.io/badge/JSON_Server-222222?style=flat-square)
</div>

<p align="center">
  <img src="docs/captures/recettes.webp" alt="Liste des recettes avec les filtres" width="100%" />
</p>
<p align="center">
  <img src="docs/captures/accueil.webp" alt="Page d'accueil" width="49%" />
  <img src="docs/captures/recette.webp" alt="Détail d'une recette : ingrédients et préparation" width="49%" />
</p>

## Ce que fait l'app

- **Parcourir** : recherche et filtres par type, difficulté et tag.
- **Consulter** : ingrédients, étapes, temps et nombre de portions.
- **Créer et modifier** ses recettes, une fois connecté.
- **Favoris** : garder les recettes qu'on aime.

## Lancer l'app

```sh
git clone https://github.com/ClichyMercury/recipe-master.git
cd recipe-master
npm install
npm run dev:all
```

Le site est sur [localhost:5173](http://localhost:5173) et l'API sur [localhost:3001](http://localhost:3001). Pour les lancer séparément : `npm run dev` et `npm run api`.

Pour essayer un compte : `demo@example.com` / `demo1234`.

## Comment c'est fait

- **Faux backend** : JSON Server fournit une API REST à partir de `db.json`.
- **Services** : les appels à l'API sont regroupés dans `src/lib/services`, avec Axios.
- **État** : des stores Svelte gèrent la session et les recettes.

```
src/
├── lib/
│   ├── components/   Composants communs, mise en page, recettes
│   ├── services/     Appels à l'API
│   └── stores/       Session et recettes
└── routes/           Pages
messages/             Traductions
```

## Limites

C'est un projet d'apprentissage. La connexion est simulée côté navigateur, sans vraie sécurité : n'y mettez pas un vrai mot de passe. L'interface est en français, et les traductions en anglais et en espagnol sont écrites mais pas encore branchées.

## Auteur

**Gaël Sassan** : [gsdot.dev](https://gsdot.dev) · [GitHub](https://github.com/ClichyMercury)
