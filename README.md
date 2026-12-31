# EGO Football Intelligence — test build

## Included
- Responsive single-page HTML/CSS/JS dashboard based on the supplied EGO prototype.
- Supabase email/password authentication.
- Player profile creation and editing.
- Training session logging, skill assessments, food expense tracking, and coach memory CRUD.
- EGO chat through the deployed `ego-chat` Supabase Edge Function; chat messages are stored in `conversations` and `messages`.
- Uses the existing Supabase tables and account-scoped RLS policies.

## Configuration
`config.js` contains the project's Supabase URL and publishable browser key. This is intended to be public. Never place a Supabase service-role/secret key or OpenRouter API key in this file.

To point this build at another Supabase project:
1. Copy `config.example.js` to `config.js`.
2. Set the project URL and publishable key.
3. Deploy the `ego-chat` Edge Function and configure its server-side `OPENROUTER_API_KEY` secret.

## Run locally
Because the Supabase JS SDK is loaded from a CDN, internet access is required.
- Easiest: open `index.html` in a modern browser.
- If browser restrictions interfere, run a local static server from this folder, e.g. `python -m http.server 8000`, then open `http://localhost:8000`.

## Supabase backend expected
Project: `bjnusicpqljgftcuttum`
Tables: `profiles`, `conversations`, `messages`, `training_sessions`, `performance_assessments`, `food_expenses`, `coach_memory`.
The current database schema and RLS policies were inspected before this build. Policies scope records to `auth.uid()`; `messages` inserts also require ownership of the parent conversation.
Edge Function: `ego-chat` (ACTIVE, JWT verification enabled).

## Important test notes
- This is a test-ready first implementation, not a production launch.
- Test with a new account and confirm email if Supabase email confirmation is enabled.
- The chat route depends on the deployed Edge Function actually completing an OpenRouter request. An ACTIVE deployment status alone does not prove the provider key/model request works.
- External artwork uses remote image URLs and may be blocked or unavailable; the app itself does not depend on the images.
- Voice coaching, image analysis, session video review, push notifications, and advanced analytics are not implemented in this first build.
- For a public launch, add stronger validation, rate limiting/abuse controls, privacy review, and end-to-end testing.