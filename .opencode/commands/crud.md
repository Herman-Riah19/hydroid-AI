# CRUD Command

## Modèle de commande
**Nom** : `crud`  
**Paramètre requis** : `--name <nom_module>` (ex: `--name users`, `--name products`, `--name trainingJobs`)  
**Alias** : aucun

## Objectif
Créer un module CRUD complet pour l'API backend (Ts.ED + TypeORM) selon l'architecture du projet définie dans AGENTS.md.

## Architecture cible (apps/api/src/)
```
entities/<Entity>.ts          # TypeORM Entity avec @tsed/schema
repositories/<Entity>Repository.ts  # Repository pattern avec Symbol.for DI
services/<Entity>Service.ts         # Business logic
controllers/<Entity>Controller.ts   # Ts.ED Controller avec docs Swagger
validators/<Entity>Dto.ts           # DTOs avec @tsed/schema validation
```

## Étapes à suivre (dans l'ordre)

### 1. Analyser l'existant
- Lister les entités existantes dans `apps/api/src/entities/`
- Identifier les patterns utilisés (Weapon, User, AIAgent, etc.)
- Vérifier les enums dans `apps/api/src/entities/enums/`

### 2. Créer l'Entity TypeORM (`apps/api/src/entities/<Name>.ts`)
```typescript
import {
  Column,
  CreateDateColumn,
  Entity,
  PrimaryGeneratedColumn,
  UpdateDateColumn,
} from "typeorm";
import { Property, Required } from "@tsed/schema";

@Entity()
export class <Name> {
  @PrimaryGeneratedColumn("uuid")
  @Property()
  id!: string;

  // Champs métier avec @Column() + @Property()
  // @Required() pour champs obligatoires
  // { unique: true } pour unicité
  // { nullable: true } pour optionnels

  @CreateDateColumn()
  @Property()
  createdAt!: Date;

  @UpdateDateColumn()
  @Property()
  updatedAt!: Date;
}
```
- Exporter dans `apps/api/src/entities/index.ts`

### 3. Créer le Repository (`apps/api/src/repositories/<Name>Repository.ts`)
```typescript
import { Injectable, registerProvider } from "@tsed/di";
import { FindOneOptions } from "typeorm";
import { AppDataSource } from "../datasources/AppDataSource.js";
import { <Name> } from "../entities/<Name>.js";

export const <NAME>_REPOSITORY = Symbol.for("<Name>Repository");

export const <Name>Repository = AppDataSource.getRepository(<Name>).extend({
  // Méthodes CRUD de base seulement (findAll, findOne, create, update, delete)
  // Pas de logique métier, pas de requêtes complexes
});

registerProvider({
  provide: <NAME>_REPOSITORY,
  useValue: <Name>Repository,
});

@Injectable()
export class <Name>Repository {
  get repository() {
    return <Name>Repository;
  }

  async findAll(): Promise<<Name>[]> {
    return this.repository.find({ order: { createdAt: "DESC" } });
  }

  async findOne(options: FindOneOptions<<Name>>): Promise<<Name> | null> {
    return this.repository.findOne(options);
  }

  async findById(id: string): Promise<<Name> | null> {
    return this.repository.findOne({ where: { id } });
  }

  async create(entity: Partial<<Name>>): Promise<<Name>> {
    return this.repository.save(this.repository.create(entity));
  }

  async update(id: string, entity: Partial<<Name>>): Promise<<Name>> {
    await this.repository.update(id, entity);
    return (await this.findById(id))!;
  }

  async delete(id: string): Promise<void> {
    await this.repository.delete(id);
  }
}
```
- Exporter dans `apps/api/src/repositories/index.ts`

### 4. Créer les DTOs/Validators (`apps/api/src/validators/<Name>Dto.ts`)
```typescript
import { Property, Required, MaxLength, MinLength, Email, Groups } from "@tsed/schema";

export class <Name>CreateDto {
  @Required()
  @Property()
  // Champs requis pour la création
}

export class <Name>UpdateDto {
  @Property()
  // Champs optionnels pour la mise à jour
}

export class <Name>ResponseDto {
  @Property()
  id!: string;
  // Tous les champs de réponse
}
```

### 5. Créer le Service (`apps/api/src/services/<Name>Service.ts`)
```typescript
import { Injectable } from "@tsed/di";
import { <Name>Repository, <NAME>_REPOSITORY } from "../repositories/<Name>Repository.js";
import { <Name> } from "../entities/<Name>.js";
import { NotFound } from "@tsed/exceptions";

@Injectable()
export class <Name>Service {
  constructor(@Inject(<NAME>_REPOSITORY) private repository: <Name>Repository) {}

  async findAll(): Promise<<Name>[]> {
    return this.repository.findAll();
  }

  async findById(id: string): Promise<<Name>> {
    const entity = await this.repository.findById(id);
    if (!entity) throw new NotFound("<Name> not found");
    return entity;
  }

  async create(data: Partial<<Name>>): Promise<<Name>> {
    return this.repository.create(data);
  }

  async update(id: string, data: Partial<<Name>>): Promise<<Name>> {
    await this.findById(id); // Vérifie existence
    return this.repository.update(id, data);
  }

  async delete(id: string): Promise<void> {
    await this.findById(id); // Vérifie existence
    await this.repository.delete(id);
  }
}
```
- Exporter dans `apps/api/src/services/index.ts`

### 6. Créer le Controller (`apps/api/src/controllers/<Name>Controller.ts`)
```typescript
import { Controller, Inject } from "@tsed/di";
import { BodyParams, PathParams, QueryParams } from "@tsed/platform-params";
import {
  Get,
  Post,
  Put,
  Delete,
  Returns,
  Summary,
  Title,
  Description,
  Status,
} from "@tsed/schema";
import { <Name>Service } from "../services/<Name>Service.js";
import { <Name> } from "../entities/<Name>.js";
import { <Name>CreateDto, <Name>UpdateDto } from "../validators/<Name>Dto.js";
import { Docs } from "@tsed/swagger";

@Controller("/<names>")
@Docs("api-docs")
export class <Name>Controller {
  @Inject()
  private <name>Service: <Name>Service;

  @Post("/")
  @Title("Create <Name>")
  @Summary("Create a new <name>")
  @Description("Add a new <name> to the database")
  @Returns(201, <Name>)
  async create<Name>(@BodyParams() body: <Name>CreateDto): Promise<<Name>> {
    return this.<name>Service.create(body as any);
  }

  @Get("/")
  @Title("Get <Name>s")
  @Summary("List all <name>s")
  @Description("Retrieve all <name>s with pagination")
  @Returns(200, Array).Of(<Name>)
  async getAll<Name>s(): Promise<<Name>[]> {
    return this.<name>Service.findAll();
  }

  @Get("/:id")
  @Title("Get <Name>")
  @Summary("Get a single <name> by ID")
  @Description("Retrieve detailed information about a <name>")
  @Returns(200, <Name>)
  async get<Name>(@PathParams("id") id: string): Promise<<Name>> {
    return this.<name>Service.findById(id);
  }

  @Put("/:id")
  @Title("Update <Name>")
  @Summary("Update <name> information")
  @Description("Modify <name> details")
  @Returns(200, <Name>)
  async update<Name>(
    @PathParams("id") id: string,
    @BodyParams() body: <Name>UpdateDto,
  ): Promise<<Name>> {
    return this.<name>Service.update(id, body as any);
  }

  @Delete("/:id")
  @Title("Delete <Name>")
  @Summary("Remove a <name>")
  @Description("Delete a <name> record")
  @Status(204)
  async delete<Name>(@PathParams("id") id: string): Promise<void> {
    await this.<name>Service.delete(id);
  }
}
```
- Exporter dans `apps/api/src/controllers/index.ts`

### 7. Enregistrer dans Server.ts
- Importer le controller dans `apps/api/src/Server.ts`
- L'ajouter au tableau `imports` ou `controllers`

### 8. Lancer la migration Prisma/TypeORM
```bash
cd apps/api && bun run prisma:migrate
# ou
cd apps/api && bun run typeorm:migration:generate
```

### 9. Vérifier la compilation
```bash
cd apps/api && bun run build
```

## Règles impératives (selon AGENTS.md)

- **Imports locaux** : ESM avec extension `.js` (ex: `from "../entities/Weapon.js"`)
- **Imports externes** : sans extension (ex: `from "@tsed/di"`)
- **Path alias API** : `src/` comme baseUrl (ex: `from "src/services/UserService"`)
- **Nommage** : fichiers kebab-case, classes PascalCase, méthodes camelCase
- **TypeScript strict** : `strict: true`, `noUncheckedIndexedAccess: true`
- **Theme dark monochrome** : pas de couleurs, gray scale uniquement
- **DI** : `@Injectable`, `@Inject`, `Symbol.for()` pour repository tokens
- **Format/Lint** : `bun run format` et `bun run lint` avant commit

## Résultat attendu

Un module CRUD complet avec :
- Entity TypeORM + décorateurs @tsed/schema
- Repository avec CRUD basique seulement
- Service avec logique métier + gestion erreurs (NotFound, BadRequest)
- Controller Ts.ED avec documentation Swagger complète (@Title, @Summary, @Description, @Returns)
- DTOs de validation séparés (Create/Update/Response)
- Tous les exports dans les fichiers `index.ts` respectifs
- Code compilant sans erreur

---

## Exemple d'utilisation

```
crud --name products
crud --name categories
crud --name orders
```