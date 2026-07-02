

Ce document définit les standards que je m'engage à respecter tout au long du développement de mon portfolio.

- **`src/app/`** : Contient les routes et layouts (App Router de Next.js).
  - Utiliser des **dossiers** pour chaque route (ex: `src/app/projets/`, `src/app/contact/`).
  - Le fichier de page principale s'appelle toujours `page.tsx`.
  - Le layout racine s'appelle `layout.tsx`.

- **`src/components/`** : Tous les composants réutilisables.
  - Sous-dossiers par catégorie : `ui/` (boutons, inputs), `layout/` (Header, Footer), `sections/` (Hero, About, Projects).

- **`src/lib/`** : Fonctions utilitaires, appels API, configurations (ex: `lib/utils.ts`).

- **`src/hooks/`** : Custom Hooks React (ex: `useWindowSize.ts`).

- **`src/types/`** : Interfaces et types TypeScript globaux (ex: `index.d.ts` ou `project.types.ts`).

- **`public/`** : Images, polices, favicon (nommés en minuscules avec des tirets).

| Type | Convention | Exemple |
| :--- | :--- | :--- |
| **Composants React** | `PascalCase.tsx` | `Header.tsx`, `ProjectCard.tsx`, `Button.tsx` |
| **Fichiers de page (App Router)** | `page.tsx` (obligatoire) | `src/app/page.tsx` |
| **Fichiers de layout** | `layout.tsx` (obligatoire) | `src/app/layout.tsx` |
| **Fichiers utilitaires / Hooks** | `camelCase.ts` | `formatDate.ts`, `useDebounce.ts` |
| **Fichiers de types** | `kebab-case.d.ts` ou `PascalCase.types.ts` | `project.types.ts` |
| **Dossiers de composants** | `PascalCase` (si composant principal) ou `kebab-case` (pour dossiers génériques) | `ProjectCard/` ou `ui/` |
| **Images / Assets** | `kebab-case.ext` (minuscules et tirets) | `logo-entreprise.png`, `photo-profil.jpg` |

| Élément | Convention | Exemple |
| :--- | :--- | :--- |
| **Variables / Constantes** | `camelCase` | `const userName = "John";` <br> `const MAX_PROJECTS = 6;` (constantes globales en `UPPER_SNAKE_CASE`) |
| **Fonctions** | `camelCase` + verbe d'action | `getProjects()`, `handleSubmit()`, `formatDate()` |
| **Props / Interfaces** | `PascalCase` avec suffixe `Props` ou `Type` | `interface HeaderProps { ... }` <br> `type ProjectType = { ... }` |
| **Événements (handlers)** | `handle` + Nom de l'élément + `Action` | `handleButtonClick()`, `handleInputChange()` |
| **État (useState)** | Nom descriptif au présent | `const [isLoading, setIsLoading] = useState(false);` |
| **Références (useRef)** | `ref` + Nom | `const headerRef = useRef(null);` |

- Utilisation prioritaire de **Tailwind CSS** (déjà configuré).
- Pour les classes réutilisables complexes, création de classes personnalisées dans `globals.css` avec `@layer components`.
- **Principe** : Éviter les conflits de noms. Pas de sélecteurs trop spécifiques.

**Exemple de nommage de classe personnalisée :**
```css
.btn-primary { ... }
.section-title { ... }