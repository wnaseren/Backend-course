# Backend Development Course

A practical, beginner-friendly backend course built on **Progressive Project-Based Learning**: students learn each Laravel concept and apply it straight away to one project that grows throughout the course.

- **Technologies, in teaching order:** PHP → MySQL → Laravel → RESTful API → Postman
- **Project:** a To-Do List that evolves into the **Task Management System**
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

- Variables and data types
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

Enough to understand how Laravel works with MySQL. Not an advanced database course.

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
| Installation | Create the Laravel project |
| Project structure | Tour the important directories and files |
| MVC architecture | See how the application is organized |
| Routing | Routes for displaying tasks |
| Controllers | `TaskController` |
| Views and Blade | Task listing page |
| Migrations | `tasks` table |
| Models | `Task` model |
| Eloquent ORM | Retrieve and manage tasks |
| CRUD operations and forms | Create, show, edit and delete tasks |
| Validation | Validate task input |
| Relationships | Tasks belong to users and categories |
| Middleware | Protect parts of the app |
| Authentication | Users register, log in and see only their own tasks |
| Authorization | Users can change only their own tasks |

### Stage 4: RESTful API, same project

Expose the existing Task Management System through an API. No separate API project.

- What an API is, REST principles
- HTTP methods and status codes
- JSON responses
- API routes and API controllers
- CRUD endpoints for tasks and categories
- API Resources
- Request validation
- API authentication with Laravel Sanctum
- Error handling

### Stage 5: Postman, testing our API

Postman is introduced as the tool for testing the API built in Stage 4. All demos use the Task Management System API.

- GET, POST, PUT, PATCH, DELETE requests
- Headers, query parameters, request bodies
- Authentication tokens
- Collections, environments, variables
- Testing responses
- Testing authentication and validation
- Testing error responses and permissions

---

## 3. Project evolution

The project is never a throwaway example. It grows only when students have learned what the next step needs.

| Step | The app can… | Unlocked by |
|---|---|---|
| 1 | Show a list of tasks | Routing, controllers, Blade |
| 2 | Store tasks in MySQL | Migrations, models, Eloquent |
| 3 | Add, edit and delete tasks | CRUD, forms |
| 4 | Reject bad input | Validation |
| 5 | Group tasks by category; add status and priority | Relationships, migrations |
| 6 | Give each user their own tasks | Authentication, middleware |
| 7 | Stop users changing others' tasks | Authorization |
| 8 | Serve tasks and categories as JSON | RESTful API |
| 9 | Accept token-authenticated API calls | Sanctum |
| 10 | Pass a full Postman collection with tests | Postman |

After step 4 the To-Do List becomes the **Task Management System**.

---

## 4. Video production

- **Narration:** Egyptian Arabic colloquial voice-over; technical terms in English; clear, professional, friendly.
- **On screen:** no presenter, no avatar, no talking character.
- **Format:** realistic desktop interaction synchronized with the narration. Typical flow: open the desktop → launch VS Code → create or open files → write code progressively while explaining it → open the terminal and run commands → open the browser or Postman to show the result → return to the editor when needed.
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
- Automated testing
- Deployment, Docker and DevOps
- System analysis and design
- Software architecture
