# TDD Command

## Modèle de commande
**Nom** : `tdd`  
**Paramètre requis** : `--module <nom_module>` (ex: `--module users`, `--module products`, `--module orders`)  
**Alias** : aucun

## Objectif
Appliquer le Test Driven Development (Développement Piloté par les Tests) pour créer un module CRUD complet : écrire les tests AVANT le code d'implémentation, en utilisant Vitest (configuré dans le projet).

## Stack de test
- **Vitest** : `bun add -D vitest` (à installer si pas présent)
- **Tests unitaires** : Repository, Service
- **Tests d'intégration** : Controller (avec SuperTest ou Ts.ED testing utils)
- **Mocking** : `vi.mock()` pour les dépendances

## Étapes à suivre (dans l'ordre)

### Phase 0 : Préparation
```bash
# Installer Vitest si pas présent
bun add -D vitest @types/node
# Configurer vitest.config.ts à la racine ou dans apps/api/
```

### Phase 1 : Écrire les tests d'abord (AVANT tout code)

#### 1.1 Créer la structure de tests
```
apps/api/tests/
├── unit/
│   ├── repositories/
│   │   └── <name>Repository.test.ts
│   └── services/
│       └── <name>Service.test.ts
└── integration/
    └── controllers/
        └── <name>Controller.test.ts
```

#### 1.2 Tests Repository (`apps/api/tests/unit/repositories/<name>Repository.test.ts`)
```typescript
import { describe, it, expect, beforeEach, vi } from "vitest";
import { <Name>Repository, <NAME>_REPOSITORY } from "src/repositories/<Name>Repository.js";
import { <Name> } from "src/entities/<Name>.js";
import { AppDataSource } from "src/datasources/AppDataSource.js";

// Mock TypeORM Repository
const mockRepository = {
  find: vi.fn(),
  findOne: vi.fn(),
  save: vi.fn(),
  create: vi.fn(),
  update: vi.fn(),
  delete: vi.fn(),
};

vi.mock("src/datasources/AppDataSource.js", () => ({
  AppDataSource: {
    getRepository: vi.fn(() => mockRepository),
  },
}));

describe("<Name>Repository", () => {
  let repository: <Name>Repository;

  beforeEach(() => {
    vi.clearAllMocks();
    repository = new <Name>Repository();
  });

  describe("findAll", () => {
    it("should return all entities ordered by createdAt DESC", async () => {
      const entities: <Name>[] = [{ id: "1" } as <Name>, { id: "2" } as <Name>];
      mockRepository.find.mockResolvedValue(entities);

      const result = await repository.findAll();

      expect(mockRepository.find).toHaveBeenCalledWith({ order: { createdAt: "DESC" } });
      expect(result).toEqual(entities);
    });

    it("should return empty array when no entities", async () => {
      mockRepository.find.mockResolvedValue([]);

      const result = await repository.findAll();

      expect(result).toEqual([]);
    });
  });

  describe("findById", () => {
    it("should return entity when found", async () => {
      const entity = { id: "1" } as <Name>;
      mockRepository.findOne.mockResolvedValue(entity);

      const result = await repository.findById("1");

      expect(mockRepository.findOne).toHaveBeenCalledWith({ where: { id: "1" } });
      expect(result).toEqual(entity);
    });

    it("should return null when not found", async () => {
      mockRepository.findOne.mockResolvedValue(null);

      const result = await repository.findById("999");

      expect(result).toBeNull();
    });
  });

  describe("create", () => {
    it("should create and save entity", async () => {
      const input = { name: "Test" } as Partial<<Name>>;
      const created = { id: "1", ...input } as <Name>;
      mockRepository.create.mockReturnValue(created);
      mockRepository.save.mockResolvedValue(created);

      const result = await repository.create(input);

      expect(mockRepository.create).toHaveBeenCalledWith(input);
      expect(mockRepository.save).toHaveBeenCalledWith(created);
      expect(result).toEqual(created);
    });
  });

  describe("update", () => {
    it("should update and return updated entity", async () => {
      const updated = { id: "1", name: "Updated" } as <Name>;
      mockRepository.update.mockResolvedValue({ affected: 1 });
      mockRepository.findOne.mockResolvedValue(updated);

      const result = await repository.update("1", { name: "Updated" });

      expect(mockRepository.update).toHaveBeenCalledWith("1", { name: "Updated" });
      expect(result).toEqual(updated);
    });

    it("should throw when entity not found after update", async () => {
      mockRepository.update.mockResolvedValue({ affected: 1 });
      mockRepository.findOne.mockResolvedValue(null);

      await expect(repository.update("999", { name: "Test" })).rejects.toThrow();
    });
  });

  describe("delete", () => {
    it("should delete entity", async () => {
      mockRepository.delete.mockResolvedValue({ affected: 1 });

      await repository.delete("1");

      expect(mockRepository.delete).toHaveBeenCalledWith("1");
    });
  });
});
```

#### 1.3 Tests Service (`apps/api/tests/unit/services/<name>Service.test.ts`)
```typescript
import { describe, it, expect, beforeEach, vi } from "vitest";
import { <Name>Service } from "src/services/<Name>Service.js";
import { <NAME>_REPOSITORY } from "src/repositories/<Name>Repository.js";
import { <Name> } from "src/entities/<Name>.js";
import { NotFound, BadRequest } from "@tsed/exceptions";

const mockRepository = {
  findAll: vi.fn(),
  findById: vi.fn(),
  create: vi.fn(),
  update: vi.fn(),
  delete: vi.fn(),
};

vi.mock("src/repositories/<Name>Repository.js", () => ({
  <NAME>_REPOSITORY: Symbol.for("<Name>Repository"),
}));

describe("<Name>Service", () => {
  let service: <Name>Service;

  beforeEach(() => {
    vi.clearAllMocks();
    service = new <Name>Service(mockRepository as any);
  });

  describe("findAll", () => {
    it("should return all entities", async () => {
      const entities = [{ id: "1" } as <Name>];
      mockRepository.findAll.mockResolvedValue(entities);

      const result = await service.findAll();

      expect(result).toEqual(entities);
    });
  });

  describe("findById", () => {
    it("should return entity when found", async () => {
      const entity = { id: "1" } as <Name>;
      mockRepository.findById.mockResolvedValue(entity);

      const result = await service.findById("1");

      expect(result).toEqual(entity);
    });

    it("should throw NotFound when not found", async () => {
      mockRepository.findById.mockResolvedValue(null);

      await expect(service.findById("999")).rejects.toThrow(NotFound);
    });
  });

  describe("create", () => {
    it("should create entity with valid data", async () => {
      const input = { name: "Test" } as Partial<<Name>>;
      const created = { id: "1", ...input } as <Name>;
      mockRepository.create.mockResolvedValue(created);

      const result = await service.create(input);

      expect(result).toEqual(created);
    });
  });

  describe("update", () => {
    it("should update existing entity", async () => {
      const existing = { id: "1", name: "Old" } as <Name>;
      const updated = { id: "1", name: "New" } as <Name>;
      mockRepository.findById.mockResolvedValue(existing);
      mockRepository.update.mockResolvedValue(updated);

      const result = await service.update("1", { name: "New" });

      expect(result).toEqual(updated);
    });

    it("should throw NotFound when entity doesn't exist", async () => {
      mockRepository.findById.mockResolvedValue(null);

      await expect(service.update("999", { name: "New" })).rejects.toThrow(NotFound);
    });
  });

  describe("delete", () => {
    it("should delete existing entity", async () => {
      const existing = { id: "1" } as <Name>;
      mockRepository.findById.mockResolvedValue(existing);
      mockRepository.delete.mockResolvedValue(undefined);

      await service.delete("1");

      expect(mockRepository.delete).toHaveBeenCalledWith("1");
    });

    it("should throw NotFound when entity doesn't exist", async () => {
      mockRepository.findById.mockResolvedValue(null);

      await expect(service.delete("999")).rejects.toThrow(NotFound);
    });
  });
});
```

#### 1.4 Tests Controller (`apps/api/tests/integration/controllers/<name>Controller.test.ts`)
```typescript
import { describe, it, expect, beforeEach, vi } from "vitest";
import { PlatformTest } from "@tsed/platform-http/testing";
import { <Name>Controller } from "src/controllers/<Name>Controller.js";
import { <Name>Service } from "src/services/<Name>Service.js";
import { <Name> } from "src/entities/<Name>.js";
import { NotFound } from "@tsed/exceptions";

describe("<Name>Controller", () => {
  beforeEach(() => {
    vi.clearAllMocks();
    return PlatformTest.create(<Name>Controller);
  });

  afterEach(() => PlatformTest.reset());

  it("should create a new <name>", async () => {
    const created = { id: "1", name: "Test" } as <Name>;
    const service = PlatformTest.get<<Name>Service>(<Name>Service);
    vi.spyOn(service, "create").mockResolvedValue(created);

    const response = await PlatformTest.inject({
      method: "POST",
      url: "/<names>",
      payload: { name: "Test" },
    });

    expect(response.statusCode).toBe(201);
    expect(response.json()).toEqual(created);
  });

  it("should get all <names>", async () => {
    const entities = [{ id: "1" } as <Name>];
    const service = PlatformTest.get<<Name>Service>(<Name>Service);
    vi.spyOn(service, "findAll").mockResolvedValue(entities);

    const response = await PlatformTest.inject({
      method: "GET",
      url: "/<names>",
    });

    expect(response.statusCode).toBe(200);
    expect(response.json()).toEqual(entities);
  });

  it("should get <name> by id", async () => {
    const entity = { id: "1" } as <Name>;
    const service = PlatformTest.get<<Name>Service>(<Name>Service);
    vi.spyOn(service, "findById").mockResolvedValue(entity);

    const response = await PlatformTest.inject({
      method: "GET",
      url: "/<names>/1",
    });

    expect(response.statusCode).toBe(200);
    expect(response.json()).toEqual(entity);
  });

  it("should return 404 when <name> not found", async () => {
    const service = PlatformTest.get<<Name>Service>(<Name>Service);
    vi.spyOn(service, "findById").mockRejectedValue(new NotFound("Not found"));

    const response = await PlatformTest.inject({
      method: "GET",
      url: "/<names>/999",
    });

    expect(response.statusCode).toBe(404);
  });

  it("should update <name>", async () => {
    const updated = { id: "1", name: "Updated" } as <Name>;
    const service = PlatformTest.get<<Name>Service>(<Name>Service);
    vi.spyOn(service, "update").mockResolvedValue(updated);

    const response = await PlatformTest.inject({
      method: "PUT",
      url: "/<names>/1",
      payload: { name: "Updated" },
    });

    expect(response.statusCode).toBe(200);
    expect(response.json()).toEqual(updated);
  });

  it("should delete <name>", async () => {
    const service = PlatformTest.get<<Name>Service>(<Name>Service);
    vi.spyOn(service, "delete").mockResolvedValue(undefined);

    const response = await PlatformTest.inject({
      method: "DELETE",
      url: "/<names>/1",
    });

    expect(response.statusCode).toBe(204);
  });
});
```

### Phase 2 : Faire tourner les tests (ils doivent échouer)
```bash
cd apps/api && bun vitest run
```
- Les tests doivent **échouer** car le code d'implémentation n'existe pas encore
- Confirmer que les tests sont bien écrits (red phase)

### Phase 3 : Écrire le code d'implémentation (make tests pass)

Créer les fichiers **un par un** pour faire passer les tests :

1. **Entity** (`apps/api/src/entities/<Name>.ts`) - faire passer tests Repository
2. **Repository** (`apps/api/src/repositories/<Name>Repository.ts`) - faire passer tests Repository
3. **DTOs** (`apps/api/src/validators/<Name>Dto.ts`) - validation
4. **Service** (`apps/api/src/services/<Name>Service.ts`) - faire passer tests Service
5. **Controller** (`apps/api/src/controllers/<Name>Controller.ts`) - faire passer tests Controller
6. **Exports** dans les `index.ts` respectifs
7. **Enregistrement** dans `Server.ts`

À chaque étape :
```bash
bun vitest run tests/unit/repositories/<name>Repository.test.ts
# puis
bun vitest run tests/unit/services/<name>Service.test.ts
# puis
bun vitest run tests/integration/controllers/<name>Controller.test.ts
```

### Phase 4 : Refaire tourner tous les tests
```bash
cd apps/api && bun vitest run
```
- **Tous les tests doivent passer** (green phase)
- Refactor si nécessaire sans casser les tests

### Phase 5 : Vérifications finales
```bash
# Lint & Format
bun run lint
bun run format

# Type-check
bunx tsc --noEmit

# Build
bun run build
```

## Règles TDD strictes

- **AUCUN code d'implémentation avant les tests** (Red-Green-Refactor)
- Tests dans `apps/api/tests/` (structure miroir du src)
- Utiliser `vitest` avec `vi.mock()` pour les dépendances
- Tester : données valides, données invalides, cas limites, erreurs (NotFound, BadRequest)
- Un test à la fois pour l'implémentation
- Couverture visée : 80%+ sur Repository, Service, Controller

## Résultat attendu

Une suite de tests complète pour le module avec :
- Tests Repository : CRUD basique + edge cases
- Tests Service : logique métier + gestion erreurs + appels repository
- Tests Controller : endpoints HTTP + codes de statut + payloads
- Code d'implémentation qui fait passer tous les tests
- Build, lint, format, type-check OK

---

## Exemple d'utilisation

```
tdd --module products
tdd --module categories
tdd --module orders
```