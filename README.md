# Topic A06: Document Databases and SQL vs NoSQL

## Authors and Contributions
- **Kamal Abbasli (Student ID: 73740, GitHub: `Kamal-Abbasli-73740`)** — Spring Boot backend architecture, PostgreSQL (Supabase) & MongoDB Atlas integration, 40-slide deck & narration synthesis, live demo recording.
- **Partner (Student ID: 74025, GitHub: `vistula-team-project-74025`)** — Dual-database data modeling, UI/API testing scenarios, narration review, repository synchronization & verification.

## Presentation & Submission Links
- **YouTube Video Recording (120+ min, Slides + Live Demo):** https://youtu.be/tv2Z9mcc9N4
- **Kamal Abbasli (73740) GitHub Repository:** https://github.com/Kamal-Abbasli-73740/presentation-sql-vs-nosql
- **Kamal Abbasli (73740) Editable PowerPoint:** https://github.com/Kamal-Abbasli-73740/presentation-sql-vs-nosql/blob/main/presentation.pptx
- **Partner (74025) GitHub Repository:** https://github.com/vistula-team-project-74025/presentation-sql-vs-nosql
- **Partner (74025) Editable PowerPoint:** https://github.com/vistula-team-project-74025/presentation-sql-vs-nosql/blob/main/presentation.pptx

## Learning Objectives
- Compare relational (SQL) and document-oriented (NoSQL) data models, schemas, indexing, querying, and consistency tradeoffs.
- Implement a single Java Spring Boot REST backend that persists data to both **PostgreSQL (Supabase)** and **MongoDB Atlas** side-by-side.
- Evaluate real-world scenarios where strict tabular schemas vs. flexible nested JSON documents (`tags` arrays) perform best.

## Contents and Timestamps
- `00:00` – Introduction, Learning Objectives & SQL vs NoSQL Foundations (Slides 1–10)
- `28:30` – Relational Modeling, ACID Transactions & PostgreSQL Architecture (Slides 11–20)
- `57:00` – Document Databases, BSON, Embedding vs Referencing & MongoDB Atlas (Slides 21–30)
- `85:30` – Spring Boot Side-by-Side Architecture, Tradeoffs & Testing (Slides 31–40)
- `114:15` – Live Application Walkthrough: Localhost UI, Supabase, MongoDB Atlas & IntelliJ Code

## Application Overview & Architecture
The `notes-demo` application (`com.vistula.notesdemo`) demonstrates SQL and NoSQL persistence simultaneously through one unified HTML/JavaScript frontend and a Java 21 / Spring Boot 4.2.0 REST API.

```mermaid
flowchart LR
    UI[HTML / JS Web UI<br/>localhost:8080] -->|JSON / HTTP| CTRL[NoteController<br/>REST Endpoints]
    CTRL -->|/api/sql/notes| SQLREPO[SqlNoteRepository<br/>Spring Data JPA]
    CTRL -->|/api/nosql/notes| NOSQLREPO[NoSqlNoteRepository<br/>Spring Data MongoDB]
    SQLREPO -->|JDBC| PG[(PostgreSQL<br/>Supabase Cloud)]
    NOSQLREPO -->|Mongo URI| MONGO[(MongoDB Atlas<br/>Document Cluster)]
