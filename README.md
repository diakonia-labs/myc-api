# myc-api

**Manage Your Church** backend API.

Manage Your Church (MYC) is an open source ERP for evangelical churches. This repository contains the server that powers the cloud and self-hosted modes of the [app](https://github.com/diakonia-labs/myc-app): it handles authentication, permissions and the PostgreSQL database that client devices sync with.

All church data is **end-to-end encrypted**: devices encrypt it before uploading, and the server only ever stores encrypted data it cannot read, whether it is the official cloud or your own self-hosted instance.

> 🚧 **Status:** early development. Setup instructions will be added as the project is bootstrapped.

## What it does

- **Authentication**: user accounts, JWT access/refresh tokens and a JWKS endpoint used by the PowerSync Service.
- **Sync uploads**: receives the encrypted changes that the local-first app queued while offline, checks authentication, tenant and permissions, and writes them to PostgreSQL.
- **Organizations, churches and roles**: multi-church / multi-campus organizations with per-church roles and invitations.
- **Key exchange**: stores users' public keys and wrapped (encrypted) church keys so authorized members can decrypt shared data. The server never holds the keys to decrypt it.
- **Domain modules**: members & families, ministries & groups, events & calendar, finances.
- **Instance discovery**: lets the app connect to any instance (official cloud or self-hosted) with a single URL.

## Tech stack

- [Go](https://go.dev/) with [chi](https://github.com/go-chi/chi) and [pgx](https://github.com/jackc/pgx)
- [PostgreSQL](https://www.postgresql.org/) (logical replication enabled)
- [sqlc](https://sqlc.dev/) for type-safe queries, [goose](https://github.com/pressly/goose) for migrations
- [PowerSync Service](https://www.powersync.com/) for streaming data to client devices, using PostgreSQL as its storage (no MongoDB required)
- [Docker](https://www.docker.com/) / Docker Compose

## Architecture

```
 myc-app (offline-first, encrypts/decrypts on device)
   │  encrypted changes (JWT)       ▲ encrypted changes
   ▼                                │
 myc-api (Go) ──writes──▶ PostgreSQL ──logical replication──▶ PowerSync Service
   └── JWKS ◀──────────── token verification ─────────────────────┘
```

## Self-hosting

Churches can run their own instance instead of using the official cloud. The full stack will be deployable with Docker Compose and consists of three containers:

| Container | Purpose |
|-----------|---------|
| `api` | This Go API |
| `powersync` | PowerSync Service |
| `postgres` | One PostgreSQL server with two databases: `myc` (application data) and `powersync_storage` (PowerSync's internal sync storage) |

Then, in the app, choose **Self-hosted** and enter your server URL.

Detailed instructions and the list of environment variables are coming soon.

## Development

Coming soon.

## Related repositories

- [myc-app](https://github.com/diakonia-labs/myc-app): cross-platform app (React Native + Electron)
- [myc-web](https://github.com/diakonia-labs/myc-web): project website, tutorials and downloads

## License

[GNU Affero General Public License v3.0](LICENSE)
