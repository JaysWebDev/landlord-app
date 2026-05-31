# Landlord App - Property Management Platform

A full-stack TypeScript property management application for landlords to manage tenants, leases, maintenance requests, and finances.

## Features

- Tenant and lease management
- Maintenance request tracking
- Financial reporting with charts
- Document storage (AWS S3)
- Google Maps integration
- Voice transcription for notes
- AI-powered assistance (LLM integration)
- Responsive dashboard UI

## Tech Stack

- **Frontend:** React 19, TypeScript, Tailwind CSS, Radix UI, Recharts
- **Backend:** Express, tRPC, Drizzle ORM
- **Database:** MySQL
- **Storage:** AWS S3
- **Build:** Vite, esbuild
- **Testing:** Vitest

## Quick Start

```bash
# Clone the repo
git clone https://github.com/JaysWebDev/landlord-app.git
cd landlord-app

# Install dependencies
pnpm install

# Set up environment variables
cp .env.example .env
# Edit .env with your database and API credentials

# Push database schema
pnpm db:push

# Start development server
pnpm dev
```

## Environment Variables

```env
DATABASE_URL=mysql://user:pass@localhost:3306/landlord_app
JWT_SECRET=your-jwt-secret
BUILT_IN_FORGE_API_URL=your-api-url
BUILT_IN_FORGE_API_KEY=your-api-key
AWS_ACCESS_KEY_ID=your-aws-key
AWS_SECRET_ACCESS_KEY=your-aws-secret
AWS_S3_BUCKET=your-bucket-name
```

## Scripts

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start development server |
| `pnpm build` | Build for production |
| `pnpm start` | Run production build |
| `pnpm check` | TypeScript type checking |
| `pnpm test` | Run tests |
| `pnpm db:push` | Generate and run DB migrations |

## License

MIT License - see [LICENSE](LICENSE) for details.
