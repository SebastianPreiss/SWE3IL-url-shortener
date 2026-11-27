# URL Shortener

A small ASP.NET Core 10 API to create short links and store them in Postgres.
A `GET /{code}` request redirects to the original URL and increments a click counter, so persistence is easy to see.

- Swagger UI at `/swagger`
- PostgreSQL via EF Core (with a checked-in migration)
- One entity, four link endpoints, one redirect endpoint
- Two Dockerfiles: a deliberately inefficient example and a multi-stage optimized image

## Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/links` | Create a short link |
| `GET` | `/api/links` | List all short links |
| `GET` | `/api/links/{code}` | Get one short link |
| `DELETE` | `/api/links/{code}` | Delete a short link |
| `GET` | `/{code}` | Redirect to the original URL (HTTP 302) |
| `GET` | `/healthz` | App + database health |

Two links are seeded on first start: `/dotnet` and `/docker`.

## Project layout

```text
url-shortener/
├── Program.cs                     # app setup, Swagger, startup migration + seed
├── Endpoints/LinkEndpoints.cs     # all endpoints
├── Models/ShortLink.cs
├── Contracts/LinkContracts.cs     # request/response records
├── Data/
│   ├── ShortLinkDbContext.cs
│   ├── ShortLinkDbContextFactory.cs  # for `dotnet ef`
│   └── Migrations/
└── .env.example
```

## Requirements

Docker with Compose v2 (the `docker compose` command). To run the API and
PostgreSQL locally:

```sh
cp .env.example .env
docker compose up --build
```

Open [http://localhost:8080/swagger](http://localhost:8080/swagger). Compose
waits for PostgreSQL to become healthy before starting the API. The API applies
its EF Core migrations on startup. PostgreSQL data is kept in the
`postgres_data` volume; stop the services with `docker compose down`.

`Dockerfile` uses separate build and runtime stages, restores dependencies
before copying the rest of the source (so the restore layer can be cached),
and runs the app as the non-root user from the .NET runtime image.
`Dockerfile.inefficient` is a single-stage SDK image that copies the complete
source tree before publishing; it is included for comparison and is not used
by Compose.

The GitHub Actions workflow builds the optimized Dockerfile on pushes and pull
requests to `main`/`master`. On pushes and version tags (`v*`), it publishes the
image to GitHub Container Registry (GHCR) with branch/version and commit-SHA
tags. The repository's Actions workflow token must have package-write access.

To run the API outside Docker you need the .NET 10 SDK and a PostgreSQL 19
instance.