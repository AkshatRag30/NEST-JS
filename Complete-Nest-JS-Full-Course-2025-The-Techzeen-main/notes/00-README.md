# NestJS Course Notes — Study Guide

## Prerequisites, Required Tools & Global Setup

Before running or experimenting with the code in these notes, ensure you have the required runtime, CLI tools, and project dependencies installed on your system.

### 1. System Requirements & Global Tools
- **Node.js** (v18.x or v20+ LTS recommended) and **npm** (bundled with Node.js):
  Verify versions:
  ```bash
  node -v
  npm -v
  ```
- **NestJS CLI** (Command Line Interface for scaffolding and generating resources):
  ```bash
  npm install -g @nestjs/cli
  ```
  Verify installation:
  ```bash
  nest --version
  ```
- **API Testing Tools**: Postman, Thunder Client (VS Code extension), Insomnia, or cURL.

### 2. Project Installation Commands
To set up and run this course project locally:
```bash
# Clone the repository and navigate into the project directory
cd Complete-Nest-JS-Full-Course-2025-The-Techzeen-main

# Install all runtime dependencies and developer tooling
npm install
```

### 3. Core Libraries & Dependencies Used in This Course
If you were building this project from scratch, here are the installation commands for each library used across these notes:
- **Core Framework & Runtime**:
  ```bash
  npm install @nestjs/core @nestjs/common @nestjs/platform-express reflect-metadata rxjs
  ```
- **Environment & Configuration**:
  ```bash
  npm install @nestjs/config
  ```
- **Validation & Transformation**:
  ```bash
  npm install class-validator class-transformer
  ```
- **Development & Testing Tools**:
  ```bash
  npm install -D @nestjs/cli @nestjs/schematics @nestjs/testing typescript ts-node jest ts-jest supertest @types/node @types/express @types/jest @types/supertest eslint prettier
  ```

This folder holds a full set of topic by topic notes built from two sources in this repo: the slide decks inside the `slides` folder, and the actual working code inside `src`. Every concept explained here points back to a real file in this project so you can open the code side by side with the note and see the idea in action instead of memorizing it in the abstract.

You are a beginner in NestJS and backend development, so every file is written assuming no prior backend knowledge. Each note explains what the concept is, why it exists, how the syntax works piece by piece, and how it connects to the rest of the request lifecycle. Code blocks are pulled directly from this project unless stated otherwise.

## How to read these notes

Go in order the first time through. Each file builds on the one before it. After the first pass, use this folder as a reference and jump straight to the topic you need.

0a. [00a-prerequisites-oop-for-nestjs.md](00a-prerequisites-oop-for-nestjs.md) — OOP prerequisites: classes, objects (`new`), constructors & TypeScript shorthand, encapsulation (`private`, `readonly`), interfaces (`implements`), composition vs inheritance, and polymorphism (why DI exists).
0b. [00b-prerequisites-typescript-and-async.md](00b-prerequisites-typescript-and-async.md) — TypeScript & Async JS prerequisites: type erasure, generics (`<T>`), enums, decorators (`@...`), `async/await` & Promises, and ES `import` vs `@Module({ imports })`.
1. [01-introduction-to-nestjs.md](01-introduction-to-nestjs.md) — what NestJS is, why it exists, what problem it solves compared to plain Express.
2. [02-project-setup-and-structure.md](02-project-setup-and-structure.md) — how this project is put together, `package.json`, `main.ts`, folder layout, npm scripts.
3. [03-architecture-overview.md](03-architecture-overview.md) — the big picture: client, controller, service, provider, module, decorators, and how a request flows through all of them.
4. [04-modules.md](04-modules.md) — the `@Module()` decorator, feature modules versus the root `AppModule`, imports/controllers/providers.
5. [05-controllers.md](05-controllers.md) — routing, `@Controller()`, `@Get/@Post/@Put/@Patch/@Delete`, reading route params and the request body.
6. [06-services-and-providers.md](06-services-and-providers.md) — `@Injectable()`, business logic, what a "provider" really means.
7. [07-dependency-injection.md](07-dependency-injection.md) — how NestJS wires classes together automatically, constructor injection, the IoC container.
8. [08-dto-and-interfaces.md](08-dto-and-interfaces.md) — shaping and validating data with DTOs and TypeScript interfaces.
9. [09-rest-api-and-http-methods.md](09-rest-api-and-http-methods.md) — what REST actually means and how this project implements a full CRUD API.
10. [10-validation-and-pipes.md](10-validation-and-pipes.md) — built-in pipes, `ValidationPipe`, and writing your own custom pipe.
11. [11-guards-and-authorization.md](11-guards-and-authorization.md) — protecting routes, `CanActivate`, custom decorators, and role-based access with `Reflector`.
12. [12-middleware.md](12-middleware.md) — logging and request preprocessing before a request ever reaches a controller.
13. [13-exception-filters.md](13-exception-filters.md) — catching errors in one centralized, consistent place.
14. [14-lifecycle-events.md](14-lifecycle-events.md) — hooks that run when a module starts up or the app shuts down.
15. [15-environment-variables-and-config.md](15-environment-variables-and-config.md) — `@nestjs/config`, `.env` files, and `ConfigService`.
16. [16-mongodb-and-nosql-intro.md](16-mongodb-and-nosql-intro.md) — conceptual introduction to MongoDB and NoSQL (this repo does not yet wire up a real database, so this note tells you exactly what is missing and what the next step would look like).
17. [17-testing-in-nestjs.md](17-testing-in-nestjs.md) — how the `.spec.ts` files and the e2e test in this repo work.
18. [18-request-lifecycle-recap.md](18-request-lifecycle-recap.md) — the whole journey of a single HTTP request through every layer, plus a map of every folder in `src` to the concept it teaches.

## A note on the source material

The slides in this repo are short, high level bullet decks (TechZeen's NestJS course). The actual depth in these notes comes from combining those bullet points with the working code in `src`, which is far more detailed than the slides alone. Where the code in this repo does something slightly different from the "textbook" way of doing it, that is called out explicitly so you understand both the theory and this project's specific choices.
