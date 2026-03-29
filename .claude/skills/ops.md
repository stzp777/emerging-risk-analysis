# GeoShock Ops Skill (Claude Code Dev-Time)

## Dev environment
cd server && npm run dev          # port 3001
cd frontend && npm run dev        # port 3000

## Test cascade engine only (no agent)
node scripts/test-cascade.js   --portfolio=test-assets/sample-portfolio.json   --scenario=S3

## Full pipeline test (dry-run, no Supabase write)
node scripts/test-run.js   --portfolio=test-assets/sample-portfolio.json   --scenario=S3 --dry-run

## Deploy server
gcloud run deploy geoshock-server   --source ./server --region asia-southeast1   --memory 1Gi --timeout 1800

## Env vars
server/.env: ANTHROPIC_API_KEY, SUPABASE_URL, SUPABASE_SERVICE_KEY
frontend/.env.local: NEXT_PUBLIC_SUPABASE_URL,
                     NEXT_PUBLIC_SUPABASE_ANON_KEY,
                     NEXT_PUBLIC_SERVER_URL