# Library Management API

A beginner project for learning **Java**, **Spring Boot**, **PostgreSQL**, and — most importantly — **Git in a team**.

This README is written for someone who is brand new to software development. It explains not just *what* to do, but *why*. You will type the code yourself (that is the whole point — you learn by typing and breaking things), and this guide explains every important line.

> **How to use this README:** Read it top to bottom the first time. After that, treat the Git section as a daily reference you keep coming back to.

---

## Table of Contents

1. [What you are building](#1-what-you-are-building)
2. [The tools you need installed](#2-the-tools-you-need-installed)
3. [How a Spring Boot project is organized](#3-how-a-spring-boot-project-is-organized)
4. [Understanding your existing files, line by line](#4-understanding-your-existing-files-line-by-line)
5. [Setting up the PostgreSQL database](#5-setting-up-the-postgresql-database)
6. [Running the project](#6-running-the-project)
7. [Building the API yourself — the layers explained](#7-building-the-api-yourself--the-layers-explained)
8. [Testing your API](#8-testing-your-api)
9. [Git: the daily team playbook](#9-git-the-daily-team-playbook)
10. [Git cheat sheet](#10-git-cheat-sheet)
11. [Glossary](#11-glossary)

--- 

## 1. What you are building

A **REST API** for a library. A REST API is just a program that other programs (or a browser, or a tool like Postman) talk to over HTTP by sending requests like "give me all books" or "add this new book".

By the end you will be able to:

- `GET` a list of all books
- `GET` one book by its id
- `POST` (create) a new book
- `PUT` (update) an existing book
- `DELETE` a book

The data lives in a **PostgreSQL** database. Spring Boot is the framework that wires everything together so you write less boilerplate.

Think of the flow like a restaurant:

```
You (client)  ->  Waiter (Controller)  ->  Kitchen (Service)  ->  Pantry (Repository)  ->  Fridge (Database)
```

Each layer has one job. We will build them one at a time in section 7.

---

## 2. The tools you need installed

| Tool | What it is | Check it works |
|------|-----------|----------------|
| **JDK 17** | The Java compiler + runtime. Your `build.gradle` pins Java 17. | `java -version` |
| **Git** | Version control — tracks every change and lets a team collaborate. | `git --version` |
| **PostgreSQL + pgAdmin** | The database and its visual admin tool. | Open pgAdmin |
| **IntelliJ IDEA** | The editor (IDE) you are already using. | — |
| **Postman** (optional) | A tool to send test requests to your API. | — |

You do **not** need to install Gradle separately. This project ships with the **Gradle wrapper** (`gradlew` / `gradlew.bat`), which downloads the correct Gradle version automatically. Always run `./gradlew` (Mac/Linux) or `gradlew.bat` (Windows) instead of a global `gradle`.

---

## 3. How a Spring Boot project is organized             

Here is your current folder tree with plain-English notes:

```
library-api/
├── build.gradle              # Project's "shopping list": dependencies + build config
├── settings.gradle           # Names the project ("library-api")
├── gradlew / gradlew.bat     # The Gradle wrapper scripts (run these, not global gradle)
├── gradle/                   # Files the wrapper needs
├── .gitignore                # List of files Git should NEVER track (build output, secrets)
├── .gitattributes            # Tells Git how to handle line endings per file type
├── .env                      # Your DB secrets (ignored by Git — never committed)
├── HELP.md                   # Auto-generated Spring help (safe to ignore)
└── src/
    ├── main/
    │   ├── java/com/example/libraryapi/
    │   │   └── LibraryApiApplication.java   # The entry point — where the app starts
    │   └── resources/
    │       └── application.properties       # Configuration (DB URL, JPA settings)
    └── test/
        └── java/com/example/libraryapi/
            └── LibraryApiApplicationTests.java  # Automated tests
```

**Key idea — package = folder.** In Java, `package com.example.libraryapi;` at the top of a file must match the folder path `com/example/libraryapi/`. When you add new classes (Book, BookController, etc.) they go in **new folders under** `com/example/libraryapi/`.

---

## 4. Understanding your existing files, line by line

### 4.1 `LibraryApiApplication.java` — the entry point

```java
package com.example.libraryapi;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class LibraryApiApplication {

    public static void main(String[] args) {
        SpringApplication.run(LibraryApiApplication.class, args);
    }

}
```

Line by line:

- `package com.example.libraryapi;` — declares which "folder"/namespace this class belongs to. Every Java file starts with this.
- `import ...SpringApplication;` and `import ...SpringBootApplication;` — pull in classes written by the Spring team so you can use them. `import` is like saying "I'll be using this tool from over there."
- `@SpringBootApplication` — an **annotation** (metadata starting with `@`). This one is three annotations bundled into one. It tells Spring: "This is a Spring Boot app. Auto-configure sensible defaults, and scan this package (and sub-packages) for my components." **This is why your Controller/Service/Repository must live under `com.example.libraryapi` — Spring only auto-discovers classes below the app class.**
- `public class LibraryApiApplication {` — defines the class. In Java, code lives inside classes.
- `public static void main(String[] args)` — the standard Java entry point. When you run the app, the JVM calls `main` first. `static` means it belongs to the class (no object needed), `void` means it returns nothing, `String[] args` are command-line arguments.
- `SpringApplication.run(LibraryApiApplication.class, args);` — the single line that boots the entire framework: starts the embedded web server, connects to the database, and wires all your components together.

### 4.2 `application.properties` — configuration

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/library_db
spring.datasource.username=${DB_USERNAME:postgres}
spring.datasource.password=${DB_PASSWORD:Nishant@7292}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
``` 

Line by line:

- `spring.datasource.url=jdbc:postgresql://localhost:5432/library_db` — where the database is. `jdbc:postgresql://` is the protocol, `localhost` = your own machine, `5432` = Postgres's default port, `library_db` = the database name (you will create this in section 5).
- `spring.datasource.username=${DB_USERNAME:postgres}` — the DB login. `${DB_USERNAME:postgres}` means "use the `DB_USERNAME` value from the `.env` file; if it's missing, fall back to `postgres`."
- `spring.datasource.password=${DB_PASSWORD:...}` — same idea for the password.
- `spring.jpa.hibernate.ddl-auto=update` — Hibernate (the tool that maps Java objects to DB tables) will **automatically create/update tables** to match your Java entity classes. `update` = adjust tables without deleting data. Great for learning; you would be more careful in production.
- `spring.jpa.show-sql=true` — print the SQL Hibernate generates to the console. Very useful for learning what is happening under the hood.
- `spring.jpa.properties.hibernate.dialect=...PostgreSQLDialect` — tells Hibernate to speak PostgreSQL's specific SQL flavor.

> ⚠️ **Security note:** the fallback password `Nishant@7292` is written directly in `application.properties`, and this file *is* committed to Git. Anyone who sees the repo sees that password. Best practice: make the fallback empty (`${DB_PASSWORD:}`) so the real value only ever lives in `.env` (which is gitignored). See the "Issues to fix" note at the end.

### 4.3 `build.gradle` — the dependency list

The important block is `dependencies { ... }`. Each line adds a library:

- `spring-boot-starter-data-jpa` — JPA/Hibernate for talking to the database with Java objects instead of raw SQL.
- `spring-boot-starter-webmvc` — lets you build web/REST endpoints.
- `org.postgresql:postgresql` (`runtimeOnly`) — the PostgreSQL driver, needed only when the app runs, not when compiling.
- `me.paulschwarz:spring-dotenv` — lets Spring read your `.env` file.
- the `testImplementation` / `testRuntimeOnly` lines — libraries used only for automated tests.

> ⚠️ Your `build.gradle` currently lists `runtimeOnly 'org.postgresql:postgresql'` **six times**. Extra copies do no harm but are messy — delete the duplicates so only one remains. See "Issues to fix."

### 4.4 `.gitignore` — what Git must ignore

Every line is a file/folder pattern Git will pretend does not exist. Yours correctly ignores:

- `build/`, `.gradle` — generated build output (never commit generated files).
- `.idea`, `*.iml` — IntelliJ's personal settings (each dev's machine differs).
- `.env` — **your secrets.** This is the line that keeps your DB password out of the repo.

**Rule of thumb:** if a file is generated by a build, or contains a secret, or is personal to your machine, it belongs in `.gitignore`.

---

## 5. Setting up the PostgreSQL database

1. Open **pgAdmin**.
2. Connect to your local server (enter your Postgres password if asked).
3. Right-click **Databases → Create → Database…**
4. Name it exactly `library_db` (must match the URL in `application.pr          operties`).
5. Save.

That is all you need — you do **not** create tables by hand. Because `ddl-auto=update` is set, Hibernate creates the `book` table for you the first time you run the app *after* you write the Book entity (section 7).

Make sure your `.env` file (already in your project, already gitignored) has your real credentials:

```
DB_USERNAME=postgres
DB_PASSWORD=your_real_password
```

---

## 6. Running the project

From the project root in a terminal:

```bash
# Windows
gradlew.bat bootRun

# Mac / Linux
./gradlew bootRun
```

Or in IntelliJ: open `LibraryApiApplication.java` and click the green ▶ next to `main`.

**What success looks like:** the console prints a Spring banner and ends with something like `Started LibraryApiApplication in 3.2 seconds`. The app is now listening on `http://localhost:8080`. Stop it with `Ctrl + C` (or the red stop button in IntelliJ).

If you see a red stack trace about `Connection refused` or `database "library_db" does not exist`, revisit section 5 — the database name, username, or password is off.

---

## 7. Building the API yourself — the layers explained

You will write four new classes. This section gives you the code and explains each line **so you can type it yourself and understand it**, not copy-paste blindly. Type it, run it, break it, fix it.

Create this folder structure under `src/main/java/com/example/libraryapi/`:

```
com/example/libraryapi/
├── LibraryApiApplication.java   (already exists)
├── model/
│   └── Book.java
├── repository/
│   └── BookRepository.java
├── service/
│   └── BookService.java
└── controller/
    └── BookController.java
```

### 7.1 The Model (Entity) — `model/Book.java`

An **entity** is a Java class that maps to a database table. One object = one row.

```java
package com.example.libraryapi.model;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Book {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String author;
    private boolean available;

    // Getters and setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }

    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }

    public String getAuthor() { return author; }
    public void setAuthor(String author) { this.author = author; }

    public boolean isAvailable() { return available; }
    public void setAvailable(boolean available) { this.available = available; }
}
```

Line by line:

- `package com.example.libraryapi.model;` — this file lives in the `model` sub-folder, so the package name ends in `.model`.
- `@Entity` — tells Hibernate "map this class to a database table." The table will be named `book` by default.
- `@Id` — marks `id` as the **primary key** (the unique identifier for each row).
- `@GeneratedValue(strategy = GenerationType.IDENTITY)` — the database auto-generates the id (1, 2, 3, …) so you never set it manually.
- `private Long id;` — the fields are `private` (encapsulation: outside code cannot touch them directly, only through getters/setters). Each field becomes a **column** in the table.
- `private String title;` / `author` / `boolean available;`     — the book's data. `available` will be a boolean column (is the book on the shelf?).
- **Getters and setters** — public methods to read (`getTitle`) and change (`setTitle`) each private field. Spring/Hibernate use these to fill objects from the DB and to read your JSON input. Note booleans use `isAvailable()` instead of `getAvailable()` by convention.

> Tip: IntelliJ can generate getters/setters for you — right-click inside the class → **Generate → Getter and Setter**. But type them by hand at least once to learn the pattern.

### 7.2 The Repository — `repository/BookRepository.java`

The **repository** is your data-access layer. The magic: you write an *interface* with no code, and Spring writes the implementation for you.

```java
package com.example.libraryapi.repository;

import com.example.libraryapi.model.Book;
import org.springframework.data.jpa.repository.JpaRepository;

public interface BookRepository extends JpaRepository<Book, Long> {
}
```

Line by line:

- `package com.example.libraryapi.repository;` — lives in the `repository` folder.
- `import com.example.libraryapi.model.Book;` — we reference the `Book` class from another package, so we import it.
- `public interface BookRepository extends JpaRepository<Book, Long>` — an **interface** (a contract, no method bodies). By extending `JpaRepository<Book, Long>` you inherit ready-made methods: `findAll()`, `findById()`, `save()`, `deleteById()`, and more. `<Book, Long>` means "this repository manages `Book` entities whose id type is `Long`."
- `{ }` — emp   ty body. You wrote zero logic, yet you get full CRUD. Spring Data generates the implementation at startup.

### 7.3 The Service — `service/BookService.java`

The **service** holds your business logic. For a simple app it mostly forwards calls to the repository, but keeping it separate is good practice — real rules (e.g. "cannot delete a borrowed book") would live here.

```java
package com.example.libraryapi.service;

import com.example.libraryapi.model.Book;
import com.example.libraryapi.repository.BookRepository;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class BookService {

    private final BookRepository bookRepository;

    public BookService(BookRepository bookRepository) {
        this.bookRepository = bookRepository;
    }

    public List<Book> getAllBooks() {
        return bookRepository.findAll();
    }

    public Book getBookById(Long id) {
        return bookRepository.findById(id)
                .orElseThrow(() -> new RuntimeException("Book not found with id " + id));
    }

    public Book createBook(Book book) {
        return bookRepository.save(book);
    }

    public Book updateBook(Long id, Book updatedBook) {
        Book book = getBookById(id);
        book.setTitle(updatedBook.getTitle());
        book.setAuthor(updatedBook.getAuthor());
        book.setAvailable(updatedBook.isAvailable());
        return bookRepository.save(book);
    }

    public void deleteBook(Long id) {
        bookRepository.deleteById(id);
    }
}
```

Line by line (the new concepts):

- `@Service` — marks this class as a Spring-managed component in the service layer. Spring creates one instance for you automatically.
- `private final BookRepository bookRepository;` — the service needs the repository to do its job. `final` means it is set once and never reassigned.
- `public BookService(BookRepository bookRepository) { this.bookRepository = bookRepository; }` — this is **constructor dependency injection**. You never write `new BookRepository()`; Spring sees the constructor needs a `BookRepository`, finds the one it created, and hands it in. This is the single most important Spring concept — components ask for what they need, Spring supplies it.
- `getAllBooks()` → `findAll()` — returns every row as a `List<Book>`.
- `getBookById(Long id)` — `findById` returns an `Optional<Book>` (a box that may or may not contain a book). `.orElseThrow(...)` says "if empty, throw an error." The `() -> new RuntimeException(...)` is a **lambda** — a short inline function.
- `createBook` → `save(book)` — inserts a new row and returns the saved book (now with its generated id).
- `updateBook` — first fetch the existing book, copy the new values onto it, then `save`. Saving an object that already has an id updates the row instead of inserting.
- `deleteBook` → `deleteById(id)` — removes the row. Returns `void` (nothing).

### 7.4 The Controller — `controller/BookController.java`

The **controller** is the front door. It maps incoming HTTP requests to Java methods and returns responses (as JSON automatically).

```java
package com.example.libraryapi.controller;

import com.example.libraryapi.model.Book;
import com.example.libraryapi.service.BookService;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/books")
public class BookController {

    private final BookService bookService;

    public BookController(BookService bookService) {
        this.bookService = bookService;
    }

    @GetMapping
    public List<Book> getAllBooks() {
        return bookService.getAllBooks();
    }

    @GetMapping("/{id}")
    public Book getBookById(@PathVariable Long id) {
        return bookService.getBookById(id);
    }

    @PostMapping
    public Book createBook(@RequestBody Book book) {
        return bookService.createBook(book);
    }

    @PutMapping("/{id}")
    public Book updateBook(@PathVariable Long id, @RequestBody Book book) {
        return bookService.updateBook(id, book);
    }

    @DeleteMapping("/{id}")
    public void deleteBook(@PathVariable Long id) {
        bookService.deleteBook(id);
    }
}
```

Line by line (the new concepts):

- `@RestController` — marks this class as a REST controller. Every method's return value is automatically converted to JSON and sent back in the HTTP response.
- `@RequestMapping("/api/books")` — the base URL for every method here. So all endpoints start with `http://localhost:8080/api/books`.
- The constructor again uses **dependency injection** to receive the `BookService`.
- `@GetMapping` (no path) — handles `GET /api/books` → returns all books.
- `@GetMapping("/{id}")` — handles `GET /api/books/5`. The `{id}` is a placeholder.
- `@PathVariable Long id` — grabs the `{id}` from the URL and puts it in the `id` parameter. For `/api/books/5`, `id` becomes `5`.
- `@PostMapping` + `@RequestBody Book book` — handles `POST /api/books`. `@RequestBody` tells Spring to read the JSON in the request body and turn it into a `Book` object (using your setters). This is how a client sends a new book.
- `@PutMapping("/{id}")` — handles `PUT /api/books/5` to update book 5. Takes both the id from the URL and the new data from the body.
- `@DeleteMapping("/{id}")` — handles `DELETE /api/books/5`.

**Now re-run the app** (section 6). On startup, watch the console: because `show-sql=true`, you will see Hibernate print a `create table book (...)` statement. Your table now exists automatically.

---

## 8. Testing your API

With the app running, use **Postman**, your browser (for GETs only), or `curl`.

Create a book:

```bash
curl -X POST http://localhost:8080/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Clean Code","author":"Robert Martin","available":true}'
```

Get all books:

```bash
curl http://localhost:8080/api/books
```

Get one book:

```bash
curl http://localhost:8080/api/books/1
```

Update it:

```bash
curl -X PUT http://localhost:8080/api/books/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Clean Code","author":"Robert C. Martin","available":false}'
```

Delete it:

```bash
curl -X DELETE http://localhost:8080/api/books/1
```

You can also check the data directly in pgAdmin: expand `library_db → Schemas → public → Tables → book`, right-click → **View/Edit Data → All Rows**.

---

## 9. Git: the daily team playbook

This is the heart of what you wanted to practice. Git tracks every change to your code and lets a team work on the same project without overwriting each other. GitHub is the shared home for the repository online (your remote is already set to `https://github.com/nix08/library-api`).

### 9.1 The five core concepts

- **Repository (repo):** the project folder that Git is tracking.
- **Commit:** a saved snapshot of your changes with a message. Think of it as a "save point" in a game.
- **Branch:** an independent line of work. `main` is the official, always-working version. You do new work on your own branch so you never break `main`.
- **Remote (`origin`):** the copy of the repo on GitHub that the whole team shares.
- **Pull request (PR):** a request to merge your branch into `main`, where teammates review it before it is accepted.

### 9.2 The golden rules for a beginner on a team

1. **Never commit directly to `main`.** Always work on a branch.
2. **Pull `main` before you start** anything new, so you begin from the latest code.
3. **Commit small and often** with clear messages.
4. **Push your branch and open a PR** — do not merge your own work into `main` without review.
5. **Never commit secrets** (`.env`, passwords). That is what `.gitignore` is for.
6. When in doubt, run **`git status`** — it tells you exactly where you are.

### 9.3 A day in the life — the standard feature workflow

Imagine your team has a task: "Add a search-books-by-author endpoint." Here is the full cycle, start to finish.

**Step 1 — Start your day: get the latest code.**

```bash
git checkout main          # switch to the main branch
git pull origin main       # download teammates' latest changes into main
```

`checkout` switches branches. `pull` = "fetch the newest commits from GitHub and merge them into my current branch." You always start from an up-to-date `main`.

**Step 2 — Create a branch for your task.**

```bash
git checkout -b feature/search-by-author
```

`-b` creates a new branch *and* switches to it. Name branches descriptively: `feature/...` for new features, `fix/...` for bug fixes. You already have a `feature/model-setup` branch — same pattern.

**Step 3 — Do your work.** Write the code in IntelliJ. Check what changed at any time:

```bash
git status     # which files changed, and are they staged?
git diff       # show the exact lines you changed
```

**Step 4 — Stage and commit in small chunks.**

```bash
git add src/main/java/com/example/libraryapi/controller/BookController.java
git commit -m "Add GET /api/books/search endpoint for author search"
```

`git add` moves changes into the "staging area" (a holding zone for the next commit). `git commit` saves them permanently with a message. **Write messages that finish the sentence "This commit will…":** *"Add author search endpoint"*, not *"stuff"* or *"changes"*.

Repeat add + commit as you complete each logical piece. Small commits are easy to review and easy to undo.

To stage everything you changed at once:

```bash
git add .          # stage all changes in the project
git commit -m "Add author search feature"
```

**Step 5 — Push your branch to GitHub.**

```bash
git push -u origin feature/search-by-author
```

`push` uploads your commits to the remote. `-u origin feature/search-by-author` links your local branch to the remote one (only needed the first push; after that just `git push`).

**Step 6 — Open a Pull Request.** Go to the repo on GitHub. It will show a banner "feature/search-by-author had recent pushes — Compare & pull request." Click it, write a short description of what you did, and create the PR. Teammates review, comment, and approve.

**Step 7 — Address review feedback.** If a reviewer asks for changes, just make them on the same branch, commit, and push again — the PR updates automatically:

```bash
# make edits, then
git add .
git commit -m "Rename variable per review feedback"
git push
```

**Step 8 — Merge.** Once approved, click **Merge pull request** on GitHub. Your work is now part of `main`. Delete the branch on GitHub when prompted (keeps things tidy).

**Step 9 — Clean up locally and start the next task.**

```bash
git checkout main
git pull origin main                          # bring the just-merged work down
git branch -d feature/search-by-author        # delete your finished local branch
```

Then loop back to Step 2 for the next task. **This nine-step loop is your daily rhythm.**

### 9.4 Scenario: a teammate changed the same file (merge conflict)

This *will* happen and it is normal — do not panic. A **merge conflict** occurs when two people change the same lines and Git cannot decide which to keep.

Say you are on your branch and want the latest `main` merged into it:

```bash
git checkout main
git pull origin main
git checkout feature/search-by-author
git merge main
```

If Git says `CONFLICT (content): Merge conflict in BookController.java`, open that file. You will see markers:

```java
<<<<<<< HEAD
    // your version of the code
=======
    // the version from main (teammate's code)
>>>>>>> main
```

- Everything between `<<<<<<< HEAD` and `=======` is **your** change.
- Everything between `=======` and `>>>>>>> main` is the **incoming** change.

**To resolve:** edit the file so it contains the correct final code, then **delete all three marker lines** (`<<<<<<<`, `=======`, `>>>>>>>`). Often you keep both changes; sometimes one. Then:

```bash
git add BookController.java     # mark the conflict as resolved
git commit                      # finish the merge (a message is pre-filled)
```

IntelliJ has a friendly visual merge tool (**Git → Resolve Conflicts**) that shows both sides side-by-side — beginners find it much easier than editing markers by hand.

### 9.5 Scenario: "I committed to the wrong branch / I need to undo"

**Undo changes to a file you have NOT committed yet** (throw away your edits):

```bash
git restore src/main/java/.../BookController.java
```

**Unstage a file you `git add`-ed but haven't committed:**

```bash
git restore --staged BookController.java
```

**Undo the last commit but keep your changes** (so you can re-commit them properly):

```bash
git reset --soft HEAD~1
```

**See your recent commits** (to find where you are):

```bash
git log --oneline
```

> ⚠️ Avoid `git reset --hard` and `git push --force` while learning — they can permanently destroy work, including teammates'. If you feel stuck, `git status` and asking a teammate is safer than a forceful command.

### 9.6 Scenario: keeping your branch fresh during a long task

If your feature takes a few days, `main` will move ahead. Regularly pull `main`'s updates into your branch so the final merge is small:

```bash
git checkout main
git pull origin main
git checkout feature/search-by-author
git merge main          # bring main's new commits into your branch
```

Do this every day or two. Small, frequent merges beat one giant painful merge at the end.

### 9.7 What good commit messages look like

| Bad | Good |
|-----|------|
| `fix` | `Fix null-pointer when book id not found` |
| `update code` | `Add PUT endpoint to update a book` |
| `asdf` | `Remove duplicate postgresql dependency from build.gradle` |
| `final version` | `Validate that book title is not empty` |

Present tense, describes *what the commit does*, specific but short.

---

## 10. Git cheat sheet

```bash
# --- Daily start ---
git checkout main
git pull origin main

# --- Start new work ---
git checkout -b feature/my-task

# --- See where you are ---
git status                 # what changed / what's staged
git diff                   # exact line changes (unstaged)
git log --oneline          # recent commit history
git branch                 # list local branches (* = current)

# --- Save work ---
git add .                  # stage all changes
git add path/to/File.java  # stage one file
git commit -m "message"    # commit staged changes

# --- Share work ---
git push -u origin feature/my-task   # first push (sets upstream)
git push                             # later pushes

# --- Update your branch with main ---
git checkout main && git pull origin main
git checkout feature/my-task && git merge main

# --- Undo (safe ones) ---
git restore File.java              # discard unstaged edits to a file
git restore --staged File.java     # unstage a file
git reset --soft HEAD~1            # undo last commit, keep the changes

# --- Cleanup ---
git branch -d feature/my-task      # delete a merged local branch
```

---

## 11. Glossary

- **JDK** — Java Development Kit; compiles and runs Java.
- **Gradle** — the build tool that compiles your code and downloads dependencies. You run it via the wrapper (`gradlew`).
- **Dependency** — an external library your project uses (listed in `build.gradle`).
- **Annotation** — metadata on code starting with `@` (e.g. `@Entity`, `@RestController`) that tells Spring how to treat a class or method.
- **Bean / Component** — an object that Spring creates and manages for you.
- **Dependency Injection (DI)** — Spring supplying the objects a class needs (via its constructor) instead of you creating them with `new`.
- **JPA / Hibernate** — the layer that maps Java objects to database rows so you rarely write SQL.
- **Entity** — a Java class mapped to a DB table (`Book`).
- **Repository** — the interface that reads/writes entities to the DB.
- **REST API** — a program other programs call over HTTP using verbs like GET/POST/PUT/DELETE.
- **Endpoint** — one callable URL + method (e.g. `GET /api/books`).
- **Commit** — a saved snapshot of changes.
- **Branch** — an independent line of development.
- **Remote / origin** — the shared copy of the repo on GitHub.
- **Pull request (PR)** — a reviewed request to merge a branch into `main`.
- **Merge conflict** — when Git cannot auto-combine two people's changes to the same lines.

---

*Built as a learning project. Break it, fix it, and commit often — that is how you learn all three: Java, Spring Boot, and Git.*
