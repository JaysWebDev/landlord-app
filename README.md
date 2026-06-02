# Landlord App 🏠

Full-stack TypeScript property management platform. Built on React 19, tRPC, and Drizzle ORM — production-ready boilerplate for landlords to manage tenants, leases, maintenance, and finances.

---

### 1. Tech Stack

| Layer | Stack |
|-------|-------|
| Frontend | React 19, TypeScript, Tailwind CSS, Radix UI, Recharts |
| Backend | Express, tRPC (end-to-end type safety) |
| ORM | Drizzle ORM |
| Database | MySQL |
| Storage | AWS S3 (document uploads) |
| Maps | Google Maps integration |
| Voice | Voice transcription for notes |
| AI | LLM chat assistant (AIChatBox component) |
| Build | Vite, esbuild |
| Testing | Vitest |
| Package Manager | pnpm |

### 2. Quick Start 🚀

#### Step 1 — Clone and install

```bash
git clone https://github.com/JaysWebDev/landlord-app.git
cd landlord-app

# Install all dependencies (root + client + server)
pnpm install
```

#### Step 2 — Configure environment

```bash
cp .env.example .env
# Edit .env with your credentials
```

Required variables:
```env
DATABASE_URL=mysql://user:pass@localhost:3306/landlord_app
JWT_SECRET=your-jwt-secret

# AWS S3 (document storage)
AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
AWS_S3_BUCKET=your-bucket

# LLM integration (for AI assistant)
BUILT_IN_FORGE_API_URL=your-api-url
BUILT_IN_FORGE_API_KEY=your-api-key
```

#### Step 3 — Set up the database and start

```bash
# Push schema to your MySQL database
pnpm db:push

# Start development server (frontend + backend)
pnpm dev
```

Frontend: `http://localhost:5173` · API: `http://localhost:3000`

### 3. Project Structure

```
landlord-app/
├── client/
│   └── src/
│       ├── pages/           # Route pages
│       ├── components/      # UI components (shadcn/radix-based)
│       │   ├── AIChatBox.tsx    # LLM chat assistant
│       │   ├── Map.tsx          # Google Maps integration
│       │   └── DashboardLayout.tsx
│       └── _core/           # Auth hooks, tRPC client
├── server/
│   ├── routers.ts           # tRPC router definitions
│   ├── db.ts                # Drizzle database connection
│   ├── storage.ts           # AWS S3 file handling
│   └── _core/
│       ├── llm.ts           # LLM integration layer
│       ├── voiceTranscription.ts
│       ├── map.ts           # Maps API
│       └── oauth.ts         # OAuth flow
├── shared/                  # Shared types (client + server)
├── drizzle/                 # Migrations
└── drizzle.config.ts
```

### 4. Scripts

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start dev server (hot reload) |
| `pnpm build` | Build for production |
| `pnpm start` | Run production build |
| `pnpm db:push` | Generate and apply migrations |
| `pnpm check` | TypeScript type check |
| `pnpm test` | Run Vitest test suite |
| `pnpm format` | Prettier format |

### 5. Architecture Notes

**tRPC** provides end-to-end type safety between the Express backend and React frontend — no manual type duplication, no REST API contracts to maintain. Add a new procedure in `server/routers.ts` and it's immediately typed on the client via `@/lib/trpc.ts`.

**Drizzle ORM** over raw SQL — schema lives in code, migrations are generated with `pnpm db:push`. The schema is in `server/db.ts`.

**AWS S3** handles document storage (lease PDFs, maintenance photos). Presigned URLs are generated server-side via `server/storage.ts` so credentials never touch the client.

### 6. Troubleshooting 🔧

**MySQL connection refused**
```bash
# Check MySQL is running
sudo systemctl status mysql

# Create the database if it doesn't exist
mysql -u root -p -e "CREATE DATABASE landlord_app;"
```

**pnpm not found**
```bash
npm install -g pnpm
```

**Type errors after adding a new tRPC route**
Run `pnpm check` — tRPC infers types automatically but the TypeScript compiler needs a clean build to pick up changes in `appRouter`.

---

Part of the [JaysWebDev](https://github.com/JaysWebDev) toolchain.
