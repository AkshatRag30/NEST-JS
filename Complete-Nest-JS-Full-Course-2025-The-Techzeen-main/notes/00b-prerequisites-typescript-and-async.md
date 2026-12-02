# 0B. Prerequisites: TypeScript, Decorators & Async JS for NestJS

## Prerequisites, Tools & Commands

Before running TypeScript and async examples locally:

```bash
# Check Node.js and npm
node -v
npm -v

# Install TypeScript & ts-node locally (already included in this project's devDependencies)
npm install -D typescript ts-node

# Compile TypeScript manually to inspect the generated JavaScript in dist/
npx tsc
```

Once you understand the OOP foundations in [00a-prerequisites-oop-for-nestjs.md](00a-prerequisites-oop-for-nestjs.md), there are **five specific TypeScript/JavaScript features** that appear in almost every NestJS file. Learning these five up front removes 90% of the visual confusion when reading NestJS code.

---

## 1. Static Types and "Type Erasure"

### What Static Types Do
TypeScript adds type labels (`: string`, `: number`, `: boolean`, `: Customer[]`) to JavaScript so your editor and compiler catch mistakes **before** you run the app:

```ts
function add(a: number, b: number): number {
  return a + b;
}

add(5, '10'); // Red error squiggle immediately while typing!
```

### The Crucial Catch: Type Erasure
Node.js **cannot run TypeScript directly**. Before your code executes (`npm run build` or `npm run start:dev`), the TypeScript compiler (`tsc`) strips out all TypeScript-only syntax and produces plain JavaScript inside `dist/`:

- **TypeScript (`src/`):**
  ```ts
  export interface Customer { id: number; name: string; }
  function greet(c: Customer): string { return `Hi ${c.name}`; }
  ```
- **Compiled JavaScript (`dist/`):**
  ```js
  // Notice the interface and ": Customer" / ": string" are COMPLETELY GONE!
  function greet(c) { return `Hi ${c.name}`; }
  ```

### Why this matters in NestJS
Because `interface` disappears completely after compilation, NestJS **cannot** inspect an `interface` at runtime to validate incoming JSON from Postman! That is why:
- **Interfaces** (`src/customer/interfaces/customer.interface.ts`) are used for internal compile-time safety.
- **Classes** (`CreateCustomerDto`) are used for incoming request validation, because JavaScript *keeps* classes at runtime (explained further in [08-dto-and-interfaces.md](08-dto-and-interfaces.md)).

---

## 2. Generics (`<T>`) — Decoding the Angle Brackets

Beginners often freeze when they see `<string>` or `<Response>` or `Partial<{...}>`. Think of a **Generic (`<T>`)** as a **parameter for a type**—just like a function takes a value parameter `(x)`, a generic takes a type parameter `<T>`.

### Real Examples from This Repo

1. **`src/ev/ev.service.ts`:**
   ```ts
   getDbUrl() {
       return this.configureService.get<string>('DATABASE_URL');
   }
   ```
   `ConfigService.get` doesn't know ahead of time whether `'DATABASE_URL'` is a string, `'PORT'` is a number, or `'IS_PROD'` is a boolean. Writing `.get<string>('DATABASE_URL')` tells TypeScript: *"Expect the returned value to be a `string`."*

2. **`src/filters/http-exception/http-exception.filter.ts`:**
   ```ts
   const response = ctx.getResponse<Response>();
   const request = ctx.getRequest<Request>();
   ```
   `ctx.getResponse()` works for both Express and Fastify. Passing `<Response>` tells TypeScript: *"Give me autocomplete for an Express `Response` object."*

3. **Built-in Utility Generics (`Partial<T>` in `src/student/student.controller.ts`):**
   ```ts
   patch(@Param('id') id: string, @Body() body: Partial<{ name: string; age: number }>)
   ```
   `Partial<...>` is a built-in TypeScript generic that takes an object type and automatically turns every field optional (`{ name?: string; age?: number }`), perfect for `PATCH` updates where you only send changed fields.

4. **Wrapper Generics (`Promise<T>`, `Array<T>`):**
   - `Promise<Customer>` means *"a Promise that will eventually resolve to a `Customer` object."*
   - `Customer[]` is shorthand for `Array<Customer>` (*"an array of `Customer` objects"*).

---

## 3. Enums (`enum`)

An **enum** (short for enumeration) gives human-readable names to a fixed set of allowed values so you never rely on error-prone raw strings.

Look at `src/guards/roles/roles.enums.ts`:

```ts
export enum Role {
    User = 'user',
    Admin = 'admin'
}
```

Used in `src/user-roles/user-roles.controller.ts`:
```ts
@Roles(Role.Admin)
```

If you typed `'admn'` by mistake as a raw string, JavaScript wouldn't warn you and your security check would silently fail. If you type `Role.Admn`, TypeScript catches the typo instantly.

---

## 4. Decorators (`@Controller`, `@Injectable`, `@Get`, `@Body`)

To a beginner, `@Controller('student')` looks like mysterious syntax invented by NestJS. In reality, **a decorator is just a regular JavaScript function that wraps or stamps metadata onto a class, method, or parameter when the file loads.**

### What a Decorator Actually Does (Plain Mental Model)

Imagine placing sticky notes on folders in a filing cabinet before the office opens:

```ts
@Controller('student')       // Sticky note on class: "Route prefix = /student"
export class StudentController {

  @Get(':id')                // Sticky note on method: "HTTP GET + path /:id"
  getOne(
    @Param('id') id: string  // Sticky note on parameter #0: "Extract URL param 'id'"
  ) {
    ...
  }
}
```

When you write `@Controller('student')`, TypeScript translates it into a function call behind the scenes:
```js
// Rough conceptual equivalent:
Controller('student')(StudentController);
```
Inside that `Controller` function, NestJS uses `reflect-metadata` to attach `{ path: 'student' }` onto `StudentController`. Nothing runs when a request arrives yet—it's just **labeling**.

Later, when `NestFactory.create(AppModule)` starts the server, NestJS reads all those sticky notes and registers the routes automatically.

**Remember:**
- Decorators run **once at startup** (when the file is imported / class is defined), *not* on every HTTP request.
- Without `"experimentalDecorators": true` and `"emitDecoratorMetadata": true` in `tsconfig.json`, TypeScript refuses to compile `@` syntax.

---

## 5. Asynchronous JS (`Promise`, `async/await`, and `Observable`)

Backend apps spend most of their time **waiting**: waiting on a database query, waiting on a file read, waiting on a third-party API call.

Because Node.js runs your JavaScript on a **single main thread**, if a database query took 500ms and froze the thread while waiting, **every other user hitting your server would freeze too**.

### Promises and `async / await`

A **`Promise`** is an IOU ticket representing a value that is not ready yet, but will either **resolve** (succeed with data) or **reject** (fail with an error) in the future.

Look at `src/main.ts`:
```ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  ...
  await app.listen(process.env.PORT ?? 3000);
}
```

- **`async`** before a function says: *"This function performs asynchronous work and always returns a `Promise`."*
- **`await`** inside an `async` function says: *"Pause **only this function** until the Promise finishes, while Node.js keeps serving other requests in the background."*

### What about `Observable` (RxJS)?

Look at `src/guards/auth/auth.guard.ts`:
```ts
canActivate(
  context: ExecutionContext,
): boolean | Promise<boolean> | Observable<boolean>
```

Notice the union return type `A | B | C` (meaning *"returns a `boolean`, OR a `Promise<boolean>`, OR an `Observable<boolean>`"*).
- A **Promise** delivers **one** future value and finishes.
- An **Observable** (from the `rxjs` library) is a stream that can deliver **zero, one, or many** values over time (like a conveyor belt).

As a beginner, you will use `async / await` and `Promise` 95% of the time; NestJS simply also accepts `Observable` because libraries like Nest Interceptors and `HttpService` use RxJS under the hood.

---

## 6. Two Completely Different Uses of the Word "Import"

Beginners constantly mix these two up in NestJS:

1. **TypeScript / ES Module `import` (at the top of every file):**
   ```ts
   import { CustomerService } from './customer.service';
   ```
   This is just **JavaScript telling the file loader where to find the file on disk** so TypeScript knows the class exists.

2. **NestJS `@Module({ imports: [...] })` (inside `*.module.ts`):**
   ```ts
   @Module({
     imports: [CustomerModule, ConfigModule.forRoot({ isGlobal: true })],
   })
   export class AppModule {}
   ```
   This is **NestJS wiring runtime features together**.

**Common Beginner Trap:** Adding `import { CustomerModule } from './customer/customer.module'` at the top of `app.module.ts` **does nothing at runtime** unless you also list `CustomerModule` inside `@Module({ imports: [CustomerModule] })`!

---

## Key Terms Recap

**Type Erasure:** TypeScript removes type annotations and interfaces when compiling to JavaScript; classes and enums survive at runtime.

**Generic (`<T>`):** A reusable placeholder for a type (e.g., `Promise<Customer>`, `Partial<Dto>`).

**Union Type (`A | B`):** A value that is allowed to be type `A` OR type `B` (e.g., `boolean | Promise<boolean>`).

**Enum:** A named set of constant values (`Role.Admin`) preventing raw-string typos.

**Decorator (`@...`):** A function attached to a class, method, property, or parameter that records metadata at startup.

**`async / await` & `Promise`:** Syntax for non-blocking I/O so the server doesn't freeze while waiting on databases or networks.

---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. Why can NestJS read constructor parameter types like `CustomerService` at runtime, even though TypeScript erases types during compilation?
**Answer:**
Normally, TypeScript erases all types. However, when `"emitDecoratorMetadata": true` is enabled in `tsconfig.json` AND the class has a decorator (`@Controller()`, `@Injectable()`), the TypeScript compiler emits a special JavaScript metadata call using the `reflect-metadata` library (`Reflect.metadata("design:paramtypes", [CustomerService])`).
- Because `CustomerService` is a **class** (which exists as a runtime constructor function in JavaScript), NestJS reads `design:paramtypes`, finds `[CustomerService]`, and knows what to inject.
- If the constructor parameter were an **interface** (`IRepo`), TypeScript emits `Object` instead of `IRepo`, which is why interfaces require manual `@Inject('TOKEN')` decorators.

#### Q2. Why does NestJS require `Promise` / `Observable` support in route handlers and guards, and what happens if you forget `await`?
**Answer:**
NestJS automatically awaits returned Promises and subscribes to returned Observables before serializing the response.
- **If you forget `await` inside a `try/catch` block:**
  ```ts
  try {
    return this.db.save(user); // Forgot "await"!
  } catch (err) {
    // NEVER CATCHES DB ERRORS! Because the function already returned the pending Promise before rejecting.
  }
  ```
  The rejection bypasses your local `catch` block and bubbles straight to NestJS's global exception filter (or crashes an async background task with an `UnhandledPromiseRejection` if nothing awaits it).

#### Q3. What is the difference between ES Module `import` statements and NestJS `@Module({ imports: [...] })`?
**Answer:**
- **ES Module `import`:** Static compile-time / module-loader instruction telling TypeScript and Node.js which file exports a symbol. Without it, the compiler reports `Cannot find name '...'`.
- **NestJS `@Module({ imports: [...] })`:** Runtime Dependency Injection configuration telling NestJS's IoC container which external feature modules' **exported providers** should be made available inside the current module's dependency scope.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. Why is Non-Blocking Asynchronous I/O critical in single-threaded runtimes like Node.js compared to multi-threaded runtimes?
**Answer:**
- In a multi-threaded server (e.g., traditional Java/Python thread-per-request), if Thread #1 waits 200ms on a PostgreSQL query, the OS scheduler parks Thread #1 and switches CPU cores to Thread #2.
- In Node.js, **all user JavaScript executes on one single Event Loop thread**. If you execute a synchronous, blocking call (like `fs.readFileSync` on a 500MB file or an unindexed `while` loop), the Event Loop freezes completely—zero other users can connect, receive responses, or even pass health checks until that blocking call completes.
- Using non-blocking `async/await` hands the I/O operation off to the OS kernel (`epoll`/`kqueue`/libuv thread pool), freeing the main Event Loop thread immediately to serve thousands of other concurrent requests while waiting.

#### Q2. What is the difference between Concurrency and Parallelism in backend execution?
**Answer:**
- **Concurrency (Structuring work to overlap waiting periods):** Dealing with *lots of things at once*. One single chef chopping onions, putting water on to boil, and cutting tomatoes while the water heats up. Node.js achieves massive I/O concurrency on a single CPU thread by interleaving async tasks during network/database wait times.
- **Parallelism (Executing multiple computations at the exact same physical instant):** Doing *lots of things at once*. Four chefs on four separate stoves cooking four dishes simultaneously on 4 CPU cores. CPU-heavy tasks (video encoding, bcrypt hashing, image resizing) require multi-core parallelism (Worker Threads, Cluster mode, or separate worker microservices) because async/await alone does not create extra CPU cores.

#### Q3. What is Type Safety at Compile Time vs Runtime Validation, and why can neither replace the other?
**Answer:**
- **Compile-Time Type Safety (TypeScript, Go, Rust, Java):**
  Verifies that **your own internal code** agrees with itself before the program ever starts. It cannot inspect external bytes arriving over a network socket after compilation!
  If a client sends `POST /customer` with `{"age": "not-a-number"}`, TypeScript's `: number` annotation is long gone in production JavaScript and cannot stop that malformed payload.
- **Runtime Validation (DTOs, JSON Schema, Zod, `class-validator`):**
  Inspects actual untrusted bytes arriving at runtime from clients, databases, or third-party webhooks and rejects malformed shapes immediately.
- **Conclusion:** Compile-time types protect you from *your own bugs*; runtime validation protects you from *untrusted external inputs*. Production backends require both.
