# Backend Development Course

A practical, beginner-friendly backend course built on **Progressive Project-Based Learning**: students learn each Laravel concept and apply it straight away to one project that grows throughout the course.

- **Technologies, in teaching order:** PHP → MySQL → Laravel → RESTful API → Postman
- **Project:** the **Inventory & Sales Management System**, built progressively from the first Laravel lessons to the API
- **Release:** MVP. Teach the essentials → understand the tools → build a real project → expand later.

---

## 1. Teaching strategy

PHP and MySQL give students just enough background to read Laravel code and understand how it talks to the database. From Laravel onward, every practical concept is applied to the same project. No lesson uses an unrelated example unless a small one is needed to explain a concept first.

### Teaching rule for every new concept

1. Explain the concept clearly.
2. Show a small, focused example when necessary.
3. Explain why we need it.
4. Apply it to the ongoing project.
5. Connect it to what was learned before.
6. Verify the result (terminal, browser or Postman).

Never introduce a feature before the concepts it depends on, and never write large blocks of code without explaining the reasoning.

---

## 2. Stages

### Stage 1: PHP essentials

Only what is needed to understand Laravel. No standalone PHP project.

**Module 1: Getting started**, in this order:

1. **Welcome: what backend is.** Introduce the course and explain what backend development means.
2. **MAMP on Windows.** Download, install and run MAMP: start Apache and MySQL, find the PHP version and the MySQL port.
3. **MAMP on macOS.** The same steps on a Mac.
4. **VS Code and your first PHP file.** Install VS Code, write and run the first PHP file from the MAMP web root, then explain comments, variables, data types and `var_dump`, ending with a small product summary.

Remaining PHP topics (Module 2 onward):

- Operators
- Conditions and loops
- Arrays
- Functions
- Forms and HTTP requests
- Basic OOP: classes and objects, inheritance and encapsulation
- Interfaces and traits (where Laravel needs them)
- Namespaces
- Composer

### Stage 2: MySQL essentials

Enough to understand how Laravel works with MySQL. Not an advanced database course. MySQL runs from MAMP, set up in Stage 1.

- What databases are
- Tables and columns
- Primary keys and foreign keys
- Basic relationships
- SQL CRUD operations
- WHERE, ORDER BY, LIMIT
- Basic JOINs
- Basic database design

### Stage 3: Laravel, building the project

Concepts are taught in a logical order and applied to the project as they arrive. Lessons are grouped naturally; one concept does not need one lesson.

| Laravel concept | Applied to the project |
|---|---|
| Installation | Create the Inventory & Sales project |
| Project structure | Tour the important directories and files |
| MVC architecture | See how the project follows MVC |
| Routing | Product routes |
| Controllers | `ProductController` |
| Views and Blade | Products listing page |
| Migrations | `products` table |
| Models | `Product` model |
| Eloquent ORM | Retrieve and manage products |
| CRUD operations and forms | Add, show, edit and delete products |
| Relationships | Products belong to categories; sales have sale items |
| Validation | Validate product, stock and sale input |
| Database transactions | Record a sale and deduct stock as one all-or-nothing operation |
| Authentication | Users log in |
| Middleware and authorization | Admin and employee roles restrict operations |

Database transactions are the one Laravel topic beyond the basics that the MVP needs: a sale must never be saved while its stock deduction fails, or the reverse. Teach why before teaching how.

### Stage 4: RESTful API, same project

Expose the existing Inventory & Sales Management System through an API. No separate API project.

- What an API is, REST principles
- HTTP methods and status codes
- JSON responses
- API routes and API controllers
- Endpoints for products, categories, inventory and sales
- API Resources
- Request validation
- API authentication with Laravel Sanctum
- Error handling

### Stage 5: Postman, testing our API

Postman is introduced as the tool for testing the API built in Stage 4. All demos use the Inventory & Sales Management System API.

- GET, POST, PUT, PATCH, DELETE requests
- Headers, query parameters, request bodies
- Authentication tokens
- Collections, environments, variables
- Testing responses
- Testing authentication and validation
- Testing error responses and permissions

---

## 3. The project: Inventory & Sales Management System

A simple business application that lets a shop manage its products, monitor stock and record sales. It is realistic enough to teach the important backend concepts, and small enough to stay an MVP.

### MVP modules

| Module | Scope |
|---|---|
| Dashboard | Total products, total sales, low-stock products, basic sales summary |
| Products | List, view, add, edit, delete; name, description, cost price, selling price, quantity, minimum stock threshold |
| Categories | Create, edit, delete; assign products to categories |
| Inventory | Current stock, add stock, record inventory movements, track stock changes, flag low stock |
| Sales | Create a sale with one or more products and quantities, calculate the total, deduct stock automatically on success, sales history and details |
| Users and permissions | Login, admin and employee roles, basic authorization |

### How the project evolves

The project is never a throwaway example. Each phase starts only when students have learned the concepts it needs. Phases describe the order of features, not one lesson each.

| Phase | The app can… | Unlocked by |
|---|---|---|
| 1. Basic product management | List, add, edit and delete products | Installation, structure, routing, controllers, Blade, migrations, models, Eloquent, CRUD |
| 2. Categories | Assign products to categories, filter by category, reject bad input | Relationships, validation |
| 3. Inventory | Adjust stock, record inventory movements, show low-stock products | Migrations, relationships, Eloquent |
| 4. Sales | Sell several products in one sale, calculate totals, deduct stock safely | Relationships, database transactions |
| 5. Users and permissions | Log in; admins and employees see and do different things | Authentication, middleware, authorization |
| 6. RESTful API | Serve products, categories, inventory and sales as JSON with Sanctum tokens | RESTful API stage |
| 7. Postman | Pass a Postman collection covering responses, errors and permissions | Postman stage |

The dashboard grows alongside the phases: product totals after phase 1, low-stock count after phase 3, sales totals after phase 4.

### Not in the MVP project

Multiple warehouses or branches, suppliers and purchase orders, returns and refunds, accounting, tax systems, complex discounts, barcodes and QR codes, advanced financial reports, business intelligence, and multi-currency support. Add none of these without the course owner's approval.

---

## 4. Video production

- **Narration:** Egyptian Arabic colloquial voice-over; technical terms in English; clear, professional, friendly.
- **On screen:** no presenter, no avatar, no talking character.
- **Format:** realistic desktop interaction synchronized with the narration. Typical flow: open the desktop → launch VS Code → create or open files → write code progressively while explaining it → open the terminal and run commands → open the browser or Postman to show the result → return to the editor when needed.
- **Local environment:** MAMP provides PHP and MySQL on both Windows and macOS. Demos show the MAMP port in use (MAMP on macOS defaults MySQL to 8889, Windows to 3306), and Laravel's `.env` must match it.
- **Tools:** use only the applications the lesson needs. Install tools on demand, not in advance.

### Approval workflow (mandatory)

1. Prepare the production assets.
2. Generate a low-resolution preview.
3. Present it for review.
4. Wait for explicit approval.
5. Apply corrections.
6. Generate the final high-quality video.

---

## 5. Out of scope for the MVP

Not included unless the project cannot be completed without it:

- Advanced PHP
- Advanced Laravel architecture and internals
- Complex design patterns and extended SOLID discussions
- Advanced database optimization
- Docker, DevOps and complex deployment
- Advanced testing infrastructure
- Large-scale system architecture
- Standalone or unrelated projects

## 6. Future versions

Candidates for later releases, built on the same project where possible:

- Advanced PHP, Laravel, MySQL and Postman
- Project extensions: warehouses and branches, suppliers and purchase orders, returns, taxes and discounts, barcodes, advanced reports
- Automated testing
- Deployment, Docker and DevOps
- System analysis and design
- Software architecture
