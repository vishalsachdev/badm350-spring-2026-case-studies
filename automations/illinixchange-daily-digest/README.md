# IlliniXchange Listings Digest

This folder stores a GitHub-safe backup of the Codex cloud automation used for the IlliniXchange daily listings summary.

## What it does

- Queries the Supabase `listings` table once per day
- Builds a concise owner summary of listing activity
- Sends that summary to Telegram
- Opens the same summary in Codex inbox for recordkeeping

## Required environment variables

- `SUPABASE_URL`
- `SUPABASE_SECRET_KEY` or `SUPABASE_SERVICE_ROLE_KEY`
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`

## Schedule

- Daily at 9:00 AM Central

## Notes

- Secrets are intentionally not stored in this repository.
- The live Codex automation may contain environment-specific values and runtime memory outside this backup.
