# 0A. Prerequisites: Object-Oriented Programming (OOP) for NestJS

## Prerequisites, Tools & Running Practice Snippets

You do not need to boot a whole NestJS server just to practice OOP concepts. You only need Node.js and TypeScript (or `ts-node`) installed in this project:

```bash
# Check Node.js and npm
node -v
npm -v

# Run any standalone TypeScript practice file directly without manual compiling:
npx ts-node path/to/practice.ts
```

If you want to practice in a browser with zero setup, you can also paste any TypeScript snippet from this note into the official [TypeScript Playground](https://www.typescriptlang.org/play).

---

## Why NestJS forces you to learn OOP first

If you previously wrote JavaScript or simple Express routes, you probably wrote plain functions:

```js
app.get('/customers', (req, res) => {
  res.json([{ id: 1, name: 'Sara' }]);
});
```

There were no classes, no constructors, no `this`, and no `implements`.

NestJS is different. Almost every single file in `src/` is a **class** using Object-Oriented Programming (OOP) ideas:
- `CustomerService` is a **class** with **private** state and **methods**.
- `CustomerController` uses a **constructor** and **composition** to hold a `CustomerService`.
- `AuthGuard`, `UppercasePipe`, `LoggerMiddleware`, and `HttpExceptionFilter` all use **interfaces** and the **`implements`** keyword.

If OOP terms feel fuzzy, NestJS syntax looks like random magic. Once OOP clicks, NestJS becomes completely predictable.

---

## 1. Classes and Objects (`new`)

### The Mental Model: Blueprint vs Real House

A **class** is a blueprint on paper. It describes what data something will hold and what actions it can perform, but the blueprint itself is not a living thing you can live in.

An **object** (also called an **instance**) is a real house built from that blueprint using the `new` keyword. You can build 1 house or 100 separate houses from the same blueprint.

```ts
// 1. THE BLUEPRINT (Class)
class BankAccount {
  owner: string;
  balance: number;

  constructor(owner: string, startingBalance: number) {
    this.owner = owner;
    this.balance = startingBalance;
  }

  deposit(amount: number) {
    this.balance += amount;
  }
}

// 2. REAL OBJECTS BUILT FROM THE BLUEPRINT (Instances)
const aliceAccount = new BankAccount('Alice', 100);
const bobAccount = new BankAccount('Bob', 500);

aliceAccount.deposit(50);
console.log(aliceAccount.balance); // 150
console.log(bobAccount.balance);   // 500 (Bob's account is completely separate!)
```

### How this maps to this NestJS repo

Look at `src/customer/customer.service.ts`:

```ts
@Injectable()
export class CustomerService {
    private customers: Customer[] = [];

    getAllCustomers(): Customer[] {
        return this.customers;
    }
    ...
}
```

`CustomerService` is a **class** (a blueprint). The twist in NestJS is that **you never type `new CustomerService()` yourself**. Instead, NestJS runs `new CustomerService()` for you once when the application starts, keeps that single instance in memory, and shares it wherever needed (more on this in [07-dependency-injection.md](07-dependency-injection.md)).

---

## 2. Properties, Methods, and `this`

Inside a class, there are only two kinds of things:
- **Properties** (variables attached to the object): data the object remembers.
- **Methods** (functions attached to the object): actions the object can perform.

Inside a method, **`this`** means **"this specific instance of the class I am currently running inside."**

Look at `src/customer/customer.service.ts`:

```ts
export class CustomerService {
    private customers: Customer[] = []; // Property

    getAllCustomers(): Customer[] {     // Method
        return this.customers;          // "this" = this CustomerService instance
    }

    addCustomer(createCustomerDto: CreateCustomerDto): Customer {
        const newCustomer: Customer = {
            id: Date.now(),
            ...createCustomerDto,
        };
        this.customers.push(newCustomer); // Push into THIS instance's array
        return newCustomer;
    }
}
```

Why do you have to write `this.customers` instead of just `customers`? Because JavaScript needs to know you mean the `customers` property living on *this object*, not a local variable created inside the `addCustomer` function.

---

## 3. Constructors and TypeScript's Shorthand Syntax

A **`constructor`** is a special method inside a class that **runs automatically at the exact moment `new ClassName(...)` is called**. Its job is to set up the object's starting state or receive the tools the object needs to work.

### The Long (Normal) Way to Write a Constructor

```ts
class CustomerController {
  private readonly customerService: CustomerService; // Step 1: declare property

  constructor(customerService: CustomerService) {    // Step 2: accept argument
    this.customerService = customerService;          // Step 3: save it onto "this"
  }

  getCustomers() {
    return this.customerService.getAllCustomers();   // Step 4: use it later
  }
}
```

### The TypeScript Shorthand Used Everywhere in NestJS

Open `src/customer/customer.controller.ts` in this repo and look at line 8:

```ts
@Controller('customer')
export class CustomerController {
    constructor(private readonly customerService: CustomerService){}

    @Get()
    getCustomers(){
        return this.customerService.getAllCustomers();
    }
}
```

Notice the `{}` body of the constructor is completely empty! Beginners often stare at this wondering where `customerService` got saved.

In TypeScript, putting an access modifier (`private`, `public`, `protected`, or `readonly`) directly in front of a constructor parameter automatically instructs TypeScript to:
1. Declare a class property named `customerService`
2. Assign the incoming constructor argument to `this.customerService`

It is **100% identical** to the 3-step long version above, just written on a single line.

---

## 4. Encapsulation and Access Modifiers (`public`, `private`, `protected`, `readonly`)

**Encapsulation** means hiding an object's internal data and only allowing outsiders to interact with it through controlled public methods.

### Why it matters (Real-World Analogy)
Think of a car's dashboard vs its engine. You interact with the steering wheel and gas pedal (`public` interface). You should *not* be allowed to reach inside the hood while driving and manually inject fuel into cylinder #3 (`private` internals). If anyone could touch internal data directly, invariants and safety rules would break.

### The 4 Modifiers in TypeScript

1. **`public`** (default if you write nothing): Anyone outside the class can read and modify it.
   - Example: `getAllCustomers()` in `CustomerService` is `public` so `CustomerController` can call it.
2. **`private`**: **Only code inside this exact class** can access it. TypeScript throws a compile error if any outside file touches it.
   - Look at `src/customer/customer.service.ts`:
     ```ts
     private customers: Customer[] = [];
     ```
   - Because `customers` is `private`, `CustomerController` **cannot** write `this.customerService.customers = []` and accidentally wipe everyone's data. It *must* go through `getAllCustomers()` or `addCustomer()`.
3. **`protected`**: Accessible inside this class AND any child classes that extend it (via `extends`), but hidden from outsiders.
4. **`readonly`**: Can only be assigned once (either at declaration or inside the `constructor`), and can never be reassigned afterward.
   - Look at `constructor(private readonly customerService: CustomerService)`:
     - `private` = nobody outside `CustomerController` can access `customerService`.
     - `readonly` = `CustomerController` itself cannot accidentally do `this.customerService = null` later.

---

## 5. Abstraction and Interfaces (`interface` & `implements`)

**Abstraction** means focusing on *what* something can do, without caring *how* it does it internally.

In TypeScript and NestJS, you will see the word `interface` used in **two different ways**. Knowing both prevents massive confusion:

### Use Case A: Interface as a Data Shape (Like a Blueprint for an Object)
Look at `src/customer/interfaces/customer.interface.ts`:

```ts
export interface Customer {
    id: number;
    name: string;
    age: number;
}
```

This describes the *shape* of a plain data object: *"If you claim to be a `Customer`, you must have a numeric `id`, a string `name`, and a numeric `age`."*

### Use Case B: Interface as a Behavior Contract (`implements`)
An interface can also require a class to have specific **methods** with exact inputs and return types. When a class uses **`implements`**, it is signing a contract promising TypeScript: *"I guarantee I contain the exact methods required by this interface."*

Look at three real files in this repo:

1. **`src/common/pipes/uppercase/uppercase.pipe.ts`**:
   ```ts
   export class UppercasePipe implements PipeTransform {
     transform(value: any, metadata: ArgumentMetadata) { ... }
   }
   ```
   The `PipeTransform` interface says: *"Any valid NestJS pipe MUST have a `transform(value, metadata)` method."* If you misspelled `transform` as `transfrom`, TypeScript would immediately show a red error squiggle because you broke the `PipeTransform` contract.

2. **`src/guards/auth/auth.guard.ts`**:
   ```ts
   export class AuthGuard implements CanActivate {
     canActivate(context: ExecutionContext): boolean | Promise<boolean> | Observable<boolean> { ... }
   }
   ```
   `CanActivate` is the contract forcing every guard to implement `canActivate(...)` returning a boolean (or async boolean).

3. **`src/filters/http-exception/http-exception.filter.ts`**:
   ```ts
   export class HttpExceptionFilter implements ExceptionFilter {
     catch(exception: HttpException, host: ArgumentsHost) { ... }
   }
   ```
   `ExceptionFilter` is the contract forcing every filter to implement `catch(...)`.

Why does NestJS love `implements`? Because NestJS doesn't care what you name your class (`AuthGuard`, `JwtGuard`, `MyWeirdSecurityCheck`). As long as it `implements CanActivate`, NestJS knows with 100% certainty it can call `.canActivate(context)` on it!

---

## 6. Inheritance (`extends`) vs Composition (Why NestJS Prefers Composition)

There are two ways for one class to reuse code from another class: **Inheritance** and **Composition**.

### Inheritance (`extends` = "IS-A" relationship)
A child class inherits all properties and methods from a parent class:

```ts
class Animal {
  breathe() { console.log('Breathing...'); }
}

class Dog extends Animal { // A Dog IS-A Animal
  bark() { console.log('Woof!'); }
}

const d = new Dog();
d.breathe(); // Inherited from Animal
d.bark();    // Defined on Dog
```

**Why deep inheritance breaks down in backend apps:**
Suppose `AdminController extends BaseAuthController` which `extends BaseLoggingController` which `extends BaseDatabaseController`. Everything gets tangled. If you change one method in `BaseDatabaseController`, ten child classes break unexpectedly. And in TypeScript, a class can only `extends` **one** parent class.

### Composition ("HAS-A" relationship)
Instead of inheriting from another class, a class **holds an instance of another class inside a property** and calls its methods:

```ts
// Instead of "CustomerController extends CustomerService",
// CustomerController HAS-A CustomerService:
export class CustomerController {
  constructor(private readonly customerService: CustomerService) {}

  getCustomers() {
    return this.customerService.getAllCustomers(); // Delegates work to the held object
  }
}
```

Notice you can hold **multiple** tools via composition (`constructor(private auth: AuthService, private db: DatabaseService, private logger: LoggerService)`), swap them out easily, and test each piece separately.

**Crucial insight:** **Composition is the entire reason Dependency Injection exists.** DI is simply NestJS supplying those composed dependencies into your constructor automatically.

---

## 7. Polymorphism (The Secret Superpower Behind Dependency Injection)

**Polymorphism** literally means "many forms." In programming, it means **different classes can share the same interface (contract), so calling code can treat them identically without knowing which specific class it actually received.**

### Concrete Example (Why DI + Polymorphism Are Best Friends)

Suppose you write a payment interface:

```ts
interface PaymentGateway {
  charge(amount: number): boolean;
}
```

Now you create two completely different classes that both sign (`implements`) that contract:

```ts
class StripeGateway implements PaymentGateway {
  charge(amount: number): boolean {
    console.log(`Charging $${amount} via Stripe API...`);
    return true;
  }
}

class FakeTestGateway implements PaymentGateway {
  charge(amount: number): boolean {
    console.log(`Pretending to charge $${amount} in unit test (no real money!).`);
    return true;
  }
}
```

Now look at `OrderService`:

```ts
class OrderService {
  // OrderService only asks for the CONTRACT (PaymentGateway), not Stripe specifically!
  constructor(private readonly gateway: PaymentGateway) {}

  checkout(total: number) {
    return this.gateway.charge(total); // Works for ANY class implementing PaymentGateway!
  }
}
```

Because of **Polymorphism**:
- In production, you pass `new OrderService(new StripeGateway())` $\rightarrow$ real credit card charges happen.
- In automated tests, you pass `new OrderService(new FakeTestGateway())` $\rightarrow$ zero real money is charged, and `OrderService` did not have to change a single line of code!

If you ever wondered *"why do senior engineers make such a big deal out of Dependency Injection?"*—**this is why.** Composition + Interfaces + Polymorphism + DI = code where you can swap real databases, real emailers, and real payment gateways with fake test doubles effortlessly.

---

## Key Terms Recap

**Class:** A blueprint describing properties (data) and methods (behavior).

**Object / Instance:** A concrete runtime value created from a class via `new`.

**`this`:** Refers to the current object instance inside a class method.

**Constructor:** The initialization method that runs automatically when an instance is created; NestJS injects dependencies here.

**Encapsulation (`private`, `public`, `readonly`):** Restricting direct access to internal data so objects protect their own consistency.

**Interface (`implements`):** A contract enforcing what shape an object has or what methods a class must define.

**Composition vs Inheritance:** Holding a helper object (`HAS-A`) instead of extending a parent class (`IS-A`). NestJS architecture is built around Composition.

**Polymorphism:** Different classes fulfilling the same interface contract so they can be swapped interchangeably without changing the caller.

---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. How are the four pillars of OOP directly represented inside a standard NestJS application?
**Answer:**
1. **Encapsulation:** Services keep internal state `private` (e.g., `private customers: Customer[] = []` in `src/customer/customer.service.ts`) and modules encapsulate providers so they remain private unless explicitly placed in `exports: [...]`.
2. **Abstraction:** Cross-cutting contracts such as `CanActivate`, `PipeTransform`, `ExceptionFilter`, `NestMiddleware`, and `OnModuleInit` abstract framework mechanics away—NestJS only interacts with a single guaranteed method (`canActivate`, `transform`, `catch`, `use`, `onModuleInit`).
3. **Composition (over Inheritance):** Controllers do not `extends` services, and services do not `extends` database connections. Instead, classes declare what they *have* via constructor injection (`constructor(private readonly service: Service)`), keeping hierarchies flat and modular.
4. **Polymorphism:** Using custom providers (`useClass`, `useValue`, `useFactory`) or test overrides (`.overrideProvider()`), NestJS can swap real implementations (e.g., `PostgresRepo`, `SendGridEmailer`) with mocks or alternative drivers while the consuming service calls the exact same interface method.

#### Q2. Why does NestJS use `implements` on Guards, Pipes, and Filters instead of `extends`?
**Answer:**
Using `implements` (e.g., `implements CanActivate`, `implements PipeTransform`) enforces a **structural contract** without forcing your class into a rigid parent-child inheritance tree:
- Your class remains free to extend another class if needed, or stay completely standalone.
- You do not inherit unwanted state, constructor requirements, or hidden lifecycle side effects from a base framework class.
- TypeScript checks at compile time that your method names, parameter types, and return types match what NestJS expects at runtime.

#### Q3. In `constructor(private readonly customerService: CustomerService) {}`, what happens if you forget the `private` (or `public`/`readonly`) keyword?
**Answer:**
If you write `constructor(customerService: CustomerService) {}` **without** an access modifier or `readonly`:
- `customerService` becomes just a local parameter that only exists while the `constructor` function is executing.
- TypeScript does **not** create `this.customerService`.
- Trying to access `this.customerService.getAllCustomers()` inside `getCustomers()` will fail with a TypeScript compile error (`Property 'customerService' does not exist on type 'CustomerController'`) and would be `undefined` at runtime.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. Why does modern backend engineering strongly favor "Composition over Inheritance"?
**Answer:**
- **The Fragile Base Class Problem:** In deep inheritance trees (`User -> AuthenticatedUser -> PremiumUser -> AdminPremiumUser`), changing a method or assumption in the base class `User` can silently break subclasses three levels down.
- **Single Inheritance Bottleneck:** Most OOP languages (TypeScript, Java, C#) only allow a class to inherit from one parent (`extends`). If a `ReportService` needs logging, database access, and PDF generation, it cannot inherit from all three.
- **Composition Flexibility:** With composition, `ReportService` holds references to `Logger`, `Repository`, and `PdfGenerator` passed via its constructor. Behavior can be swapped at runtime, multiple capabilities can be combined freely, and each component can be unit-tested independently.

#### Q2. Explain Encapsulation and Invariants from first principles. Why shouldn't properties just all be `public`?
**Answer:**
An **invariant** is a rule about an object's data that must *always* remain true (e.g., *"A bank account balance must never become negative"* or *"An order's total must equal the sum of its line items"*).
- If properties are `public`, any external file can mutate `account.balance = -500` directly, bypassing validation and corrupting state.
- By making `balance` `private` and exposing only `withdraw(amount)` and `deposit(amount)` methods, the class guards its own invariants in one single place—no external code can put the object into an illegal state.

#### Q3. Explain the Liskov Substitution Principle (the "L" in SOLID) and how Polymorphism depends on it.
**Answer:**
- **Definition:** Objects of a subtype (or classes implementing an interface) should be completely substitutable for the base type without breaking the correctness of the program.
- **Example Violation:** Suppose an interface `StorageDriver` has `save(file)` and `delete(file)`. You create a `ReadOnlyArchiveDriver implements StorageDriver` where `delete()` throws `NotImplementedError`. Any caller expecting any `StorageDriver` to support deletion will crash at runtime when handed the archive driver.
- **First-Principles Rule:** If a polymorphic implementation cannot honor the full behavioral contract (inputs, outputs, side effects, and error guarantees) of its interface, it violates Liskov Substitution and the interface should be split into smaller, finer-grained interfaces (Interface Segregation Principle).
