# Health Forum: Project Overview

A quick look at what the project is, how it is organized, and which technologies it uses.

## What it is

Health Forum is a web app where people discuss health conditions. Users sign up, choose the diseases they are interested in, and then write posts, comment, reply, like and rate. Admins manage users and diseases.

## Technologies

| Area | Technology |
|---|---|
| Frontend | Angular 19, TypeScript 5.7, RxJS |
| UI | Angular Material, PrimeNG (star rating), ngx-toastr (notifications) |
| Backend | Kotlin 1.9, Spring Boot 3.4, Java 21, Gradle |
| Security | Spring Security, JWT, BCrypt password hashing |
| Database | PostgreSQL 16, Spring Data JPA (Hibernate), Flyway migrations |
| Email | Spring Mail over SMTP |
| AI | Google Gemini (`@google/genai`), used for content moderation |
| Containers | Docker, Docker Compose, Nginx (serves the frontend) |
| Deployment | Kubernetes (Minikube locally) |
| CI | GitHub Actions, Docker Hub |

## How the parts connect

```
Browser
   |
   v
Nginx (Angular app)  -- /api/* -->  Spring Boot backend  -->  PostgreSQL
   |                                        |
   v                                        v
Gemini API (called from the browser)   SMTP server (verification emails)
```

The frontend always calls the backend through relative `/api` URLs. Nginx forwards them in Docker and Kubernetes, and `frontend/proxy.conf.json` does it during local development.

## Folder structure

```
health-forum/
├── backend/                  Spring Boot API
│   └── src/main/
│       ├── kotlin/com/sorsix/healthforum/
│       │   ├── config/       Security setup and JWT filters
│       │   ├── controller/   REST endpoints
│       │   ├── service/      Business logic (interfaces, with most implementations in impl/)
│       │   ├── repository/   Database access
│       │   ├── model/        Entities, DTOs, enums, exceptions, projections
│       │   ├── security/     Helpers for the current user and permissions
│       │   └── utility/      JWT creation and validation
│       └── resources/
│           ├── application.properties
│           └── db/migrations/   Flyway SQL scripts
├── frontend/                 Angular app
│   └── src/app/
│       ├── components/       Pages and UI pieces
│       ├── services/         Calls to the backend and to Gemini
│       ├── models/           TypeScript types
│       ├── routes-guard/     AuthGuard (logged in) and RoleGuard (admin)
│       └── interceptor/      Adds the JWT to every request
├── k8s/                      Kubernetes manifests, numbered in apply order
├── .github/workflows/ci.yml  CI pipeline
└── docker-compose.yml        Runs the database, backend and frontend together
```

## Main features

- **Accounts:** sign up, email verification (the link is valid for 24 hours), login, profile editing.
- **Diseases:** a starter list is added automatically when the table is empty. Users pick the ones that interest them.
- **Forum:** posts linked to diseases, with content search and filtering by disease (the API also supports search by title).
- **Interaction:** comments, replies, likes, and ratings from 1 to 5.
- **AI moderation:** Gemini checks posts, comments and replies for spam and relevance. If Gemini is unavailable, the content is treated as acceptable.
- **Admin panel:** view, search, edit and delete users.

## Frontend pages

| Route | Page | Access |
|---|---|---|
| `/login`, `/signup`, `/verify-email` | Authentication | Everyone |
| `/home` | Post list | Logged in |
| `/diseasePosts/:id` | Posts for one disease | Logged in |
| `/post/:id`, `/userPost/:id` | Post details | Logged in |
| `/create-forum` | New post | Logged in |
| `/select-diseases` | Choose diseases | Logged in |
| `/profile` | User profile | Logged in |
| `/admin-panel` | User management | Admin |

## Backend API

| Path | Purpose |
|---|---|
| `/api/login`, `/api/signup`, `/api/verify-email`, `/api/resend-verification` | Authentication (public) |
| `/api/profile` | Current user's profile and diseases |
| `/api/forum` | Posts |
| `/api/comments` | Comments |
| `/api/reply` | Replies |
| `/api/posts/{postId}/like`, `/likes`, `/like-count` | Likes |
| `/api/ratings` | Ratings |
| `/api/diseases` | Diseases (only admins can add or delete) |
| `/api/user-diseases` | Links between users and diseases |
| `/api/admin` | User management (admin only) |

Every endpoint that is not public needs an `Authorization: Bearer <token>` header. Tokens last 30 days. The two roles are `USER` and `ADMIN`.

## Database

| Table | Contents |
|---|---|
| `users` | Accounts, roles, verification status |
| `email_verification_token` | Email verification tokens |
| `diseases` | Diseases, with category and description |
| `user_diseases` | Diseases each user selected |
| `forum_posts` | Posts |
| `post_diseases` | Diseases each post is about |
| `forum_comments` | Comments on posts |
| `replies` | Replies to comments |
| `post_likes` | One like per user per post |
| `post_ratings` | One rating per user per post |

The view `v_health_forum_post` combines posts with their author, average rating and like count.

To change the schema, add a new `V<number>__<description>.sql` file in `backend/src/main/resources/db/migrations/data`. Do not edit a migration that has already run.

## Running it

| Way | How |
|---|---|
| Docker Compose | Copy `.env.example` to `.env`, fill it in, run `docker compose up --build`, open `http://localhost` |
| Local development | Start PostgreSQL with a `health-forum` database, run `./gradlew bootRun` in `backend`, then `npm install` and `npm start` in `frontend`, open `http://localhost:4200` |
| Kubernetes | Follow [STARTUP.md](STARTUP.md) |

Settings such as the database URL, JWT secret and mail account come from environment variables. `application.properties` lists all of them. The Gemini key is set in `frontend/src/environments/environment.ts`. Never commit real keys or passwords.

## CI and tests

On every push or pull request to `master`, GitHub Actions runs the backend tests. On a push, it also builds both Docker images and uploads them to Docker Hub. Deployment to Kubernetes is manual.

Tests are minimal for now: one backend test checks that the application starts, and the frontend has none.
