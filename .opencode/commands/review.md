# Review Command

## Modèle de commande
**Nom** : `review`  
**Paramètre** : aucun (revue du code actuel)  
**Alias** : aucun

## Objectif
Faire une revue de code complète avant tout commit pour le projet TypeScript/Node.js (Ts.ED, TypeORM, Next.js, Bun). Informer l'utilisateur de tout ce que le code fait.

## Étapes à suivre (dans l'ordre)

### 1. Supprimer les imports inutilisés
- Identifier tous les imports non utilisés avec `bunx @tsed/cli lint` ou ESLint
- Lancer `bun run lint` pour détecter les imports inutilisés (règle `@typescript-eslint/no-unused-vars`)
- Les supprimer de chaque fichier concerné

### 2. Supprimer le code mort
- Identifier les fonctions/classes non exportées ni utilisées
- Vérifier les fichiers `index.ts` (barrel exports) pour les exports orphelins
- Supprimer le code inutilisé

### 3. Vérifier le linter (ESLint)
```bash
bun run lint
```
- **0 erreur requise** - Corriger toutes les erreurs ESLint
- Config partagée : `@hydroid/eslint-config`

### 4. Vérifier le formatage (Prettier)
```bash
bun run format
# ou pour vérifier seulement
bunx prettier --check "**/*.{ts,tsx,md}"
```
- Corriger tous les problèmes de formatage
- Config partagée dans `packages/eslint-config`

### 5. Vérifier le typage TypeScript
```bash
cd apps/api && bunx tsc --noEmit
cd apps/web && bunx tsc --noEmit
```
- **0 erreur requise** - `strict: true`, `noUncheckedIndexedAccess: true`
- Vérifier aussi les configs partagées `@hydroid/typescript-config`

### 6. Vérifier le build
```bash
bun run build
```
- Tous les packages doivent compiler sans erreur
- Turbo build à la racine

### 7. Vérifier le respect des AGENTS.md (Code Style Guidelines)

**TypeScript Configuration** :
- `strict: true`, `noUncheckedIndexedAccess: true`
- API: `experimentalDecorators: true`, `emitDecoratorMetadata: true` (Ts.ED)
- Web: extends `@hydroid/typescript-config/nextjs.json`

**Imports** :
- **Local files** : ESM avec `.js` extension (ex: `from "../entities/User.js"`)
- **External packages** : sans extension (ex: `from "@tsed/di"`)
- **API** : peut utiliser `src/` path alias (ex: `from "src/services/UserService"`)
- **Web** : utilise `@/` alias (ex: `from "@/components/theme-provider"`)
- **UI package** : `@hydroid/ui/components/ui/button`

**Naming Conventions** :
| Element | Convention | Example |
|---------|------------|---------|
| Files | kebab-case | `user-service.ts` |
| Classes | PascalCase | `UserService` |
| Interfaces | PascalCase | `UserDto` |
| Enums | PascalCase | `SearchStatus` |
| Methods/Functions | camelCase | `findByEmail()` |
| Variables | camelCase | `existUser` |
| Constants | UPPER_SNAKE_CASE | `USER_REPOSITORY` |

**Entity Pattern (TypeORM + Ts.ED)** :
```typescript
@Entity()
export class User {
  @PrimaryGeneratedColumn("uuid") @Property() id!: string;
  @Column({ unique: true }) @Required() @Property() email!: string;
  @CreateDateColumn() @Property() createdAt!: Date;
  @UpdateDateColumn() @Property() updatedAt!: Date;
}
```

**Repository Pattern** :
- `Symbol.for()` pour DI tokens
- `extend()` pour méthodes custom
- Classe wrapper `@Injectable()` avec getter `repository`

**Controller Pattern (Ts.ED)** :
- `@Controller("/path")`, `@Docs("api-docs")`
- Décorateurs : `@Get`, `@Post`, `@Put`, `@Delete`
- Documentation : `@Title`, `@Summary`, `@Description`, `@Returns`, `@Status`
- Validation : `@BodyParams()`, `@PathParams()`, `@QueryParams()`, `@Groups()`

**Error Handling** :
- API: `throw new BadRequest("message")` from `@tsed/exceptions`
- Disponibles: `BadRequest`, `NotFound`, `Unauthorized`, `Forbidden`

**React/Next.js** :
- Client components: `"use client"` directive
- Server components: default (no directive)
- Styling: Tailwind CSS v4 via `@hydroid/ui/globals.css`
- Utility: `cn()` from `clsx` + `tailwind-merge`
- Icons: `lucide-react`

**Styling (Dark Monochrome Theme)** :
- Backgrounds: `bg-black`, `bg-gray-900`, `bg-gray-950`
- Text: `text-gray-100`, `text-gray-400`, `text-gray-500`
- Buttons: `bg-gray-700`, `bg-gray-100` (inverted)
- Borders: `border-gray-800`, `border-gray-700`
- **NO COLORS** - gray scale only, avoid gradients

**Architecture** :
```
apps/api/src/     apps/web/app/
├── controllers/  ├── (authentification)/
├── services/     ├── (dashboard)/
├── repositories/ │   ├── dashboard/
├── entities/     │   ├── osint/
├── validators/   │   ├── scraping/
├── tools/        │   └── ai-hub/
└── datasources/  └── layout.tsx
```

### 8. Vérifier les tests (si existants)
```bash
bun vitest run
```
- Tous les tests doivent passer

### 9. Avant tout commit - Informer l'utilisateur
L'utilisateur doit être informé de :
- **Ce que le code fait** (fonctionnalités implémentées/modifiées)
- **Quels fichiers** ont été créés, modifiés ou supprimés
- **Que toutes les vérifications sont passées** (lint, format, type-check, build, tests)
- **Que le code respecte AGENTS.md** (naming, imports, patterns, theme)
- **Détails des corrections** apportées lors de la revue

## Résultat attendu

Un rapport de revue listant :
- Fichiers modifiés/créés/supprimés
- Erreurs trouvées et corrigées (par catégorie: lint, format, type, build)
- Confirmation que toutes les vérifications passent
- Résumé de ce que le code fait (fonctionnalités)
- Points d'attention ou recommandations

---

## Exemple d'utilisation

```
review
```