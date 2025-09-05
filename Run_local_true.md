# Run Midday Locally (Truly Local)

This guide runs Midday fully local using PostgreSQL and Redis (no hosted Supabase/Upstash).

## Prerequisites
- Bun (package manager/runtime)
- Git
- PostgreSQL (v12+ recommended)
- Redis

Ubuntu/Debian quick install:
```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib redis-server postgresql-12-pgvector
sudo systemctl start postgresql
sudo systemctl start redis-server
```

## 1) Clone + Install
```bash
git clone https://github.com/midday-ai/midday.git
cd midday
bun install
```

## 2) Local Database Setup
Create DB and enable required extensions:
```bash
sudo -u postgres createdb midday
sudo -u postgres psql -d midday -c "CREATE EXTENSION IF NOT EXISTS \"uuid-ossp\";"
sudo -u postgres psql -d midday -c "CREATE EXTENSION IF NOT EXISTS \"pgcrypto\";"
sudo -u postgres psql -d midday -c "CREATE EXTENSION IF NOT EXISTS \"vector\";"
```
Generated column helpers (immutable):
```bash
sudo -u postgres psql -d midday -c "
CREATE OR REPLACE FUNCTION generate_inbox_fts(display_name text, product_names text)
RETURNS tsvector AS $$
  SELECT to_tsvector('english', coalesce(display_name,'') || ' ' || coalesce(product_names,''));
$$ LANGUAGE sql IMMUTABLE;

CREATE OR REPLACE FUNCTION extract_product_names(products_json json)
RETURNS text AS $$
  SELECT '';
$$ LANGUAGE sql IMMUTABLE;
"
```

Apply schema with Drizzle (from repo package):
```bash
cd packages/db
DATABASE_SESSION_POOLER="postgresql://postgres:password@localhost/midday" bunx drizzle-kit push
```
Note: If your local postgres has no password, set one: `sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'password';"`

## 3) Environment Variables

### API `apps/api/.env`
Start from template:
```bash
cp apps/api/.env-template apps/api/.env
```
Minimum local values:
```ini
# Database
DATABASE_PRIMARY_URL="postgresql://postgres:password@localhost:5432/midday"
DATABASE_FRA_URL="postgresql://postgres:password@localhost:5432/midday"
DATABASE_SJC_URL="postgresql://postgres:password@localhost:5432/midday"
DATABASE_IAD_URL="postgresql://postgres:password@localhost:5432/midday"
DATABASE_PRIMARY_POOLER_URL="postgresql://postgres:password@localhost:5432/midday"
DATABASE_SESSION_POOLER="postgresql://postgres:password@localhost/midday"

# Redis
REDIS_URL=redis://localhost:6379

# Engine (local)
ENGINE_API_URL=http://localhost:3002
ENGINE_API_KEY=secret

# Misc (dummies fine for local)
RESEND_API_KEY=dummy-resend-key
OPENAI_API_KEY=dummy-openai
ALLOWED_API_ORIGINS="http://localhost:3001"
LOG_LEVEL=debug
INVOICE_JWT_SECRET=local-invoice-secret
MIDDAY_ENCRYPTION_KEY=local-encryption-key
MIDDAY_DASHBOARD_URL="http://localhost:3001"
NODE_ENV=development
```

### Dashboard `apps/dashboard/.env.local`
Start from example:
```bash
cp apps/dashboard/.env-example apps/dashboard/.env.local
```
Minimum local values:
```ini
NEXT_PUBLIC_URL=http://localhost:3001
NEXT_PUBLIC_API_URL=http://localhost:3003
RESEND_API_KEY=dummy-resend-key
RESEND_AUDIENCE_ID=dummy
ENGINE_API_KEY=secret
ENGINE_API_URL=http://localhost:3002
# If you run a local Supabase, set these. Otherwise leave as-is.
NEXT_PUBLIC_SUPABASE_URL=http://localhost:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=local-anon
NEXT_PUBLIC_SUPABASE_ID=midday
SUPABASE_SERVICE_KEY=local-service
```

## 4) Run Locally
In separate terminals:

API:
```bash
cd apps/api
bun run dev
# http://localhost:3003
```

Dashboard:
```bash
cd apps/dashboard
bun run dev
# http://localhost:3001
```

Engine (optional, requires Cloudflare Wrangler):
```bash
cd apps/engine
wrangler dev --port 3002
```

## 5) Troubleshooting
- Postgres auth error: set password `ALTER USER postgres PASSWORD 'password';`
- Missing extension errors: ensure uuid-ossp, pgcrypto, vector are created in the `midday` DB
- Ports busy: change `-p` for Next.js or `PORT` for API
- Redis: ensure `sudo systemctl status redis-server` shows active

## Notes
- This setup avoids hosted Supabase/Upstash by using local PostgreSQL and Redis.
- Some features (auth, emails, bank connectors) use dummy keys in local dev.
