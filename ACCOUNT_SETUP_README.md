# Muhammed's Dream World — Account setup

The website now includes a Supabase Authentication interface for:
- Creating an account with name, email and password
- Email/password sign-in and sign-out
- Persistent sessions across visits/devices (after sign-in)
- Email confirmation (when enabled in Supabase)
- Password reset by email and setting a new password

## 1. Create the authentication project

1. Create a project at https://supabase.com/.
2. In the project dashboard, open **Authentication → Providers → Email** and enable email/password sign-in. Keep email confirmation enabled for a public website.
3. Open **Project Settings → API** (or the API Keys page in the current dashboard) and copy the **Project URL** and the public **publishable key** (or legacy `anon` key). Never use the `service_role` key or any secret key in a browser file.

## 2. Connect the website

Open `index.html` in a code editor. Near the bottom, find:

```js
const SUPABASE_URL = 'YOUR_SUPABASE_PROJECT_URL';
const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY';
```

Replace those two placeholder values with your own Project URL and public publishable/anon key. Do not share the keys in public chats. The publishable/anon key is designed for browser use; the service-role key is not.

## 3. Configure allowed website URLs

In **Authentication → URL Configuration**:

- Set **Site URL** to the final HTTPS address where the website will be hosted.
- Add that exact address to **Redirect URLs**.
- For local development, add the exact local origin/path you use (for example `http://localhost:5500/muhammed_s_dream_world_with_accounts.html`).

Use a local web server or a hosted HTTPS website for testing. Do not rely on opening the file directly with `file://` for email confirmation or password-reset redirects.

## 4. Test the account flow

1. Publish the configured `index.html` file to your website.
2. Create an account using an email address you can access.
3. Open the confirmation email and follow its link back to the website.
4. Sign in, close/reopen the page, and confirm the session is still active.
5. Sign out, then test **Forgot password?** and follow the email link to set a new password.

## Security notes

- Passwords are submitted directly to Supabase Auth over HTTPS; this website does not save passwords in local storage.
- The browser key in the HTML is a public client key. Never put a Supabase `service_role` key or any secret key in frontend code.
- The account system currently uses Supabase Auth user metadata for the display name. No extra user-profile database table is required for this login flow.
- If you later add private user data (saved projects, private idea blueprints, billing, etc.), create database tables with Row Level Security (RLS) policies that restrict each row to its owner. Do not expose private records through public policies.

## Current activation status

The account interface and Supabase integration are included, but the two project values are intentionally left as placeholders because only the project owner can create the Supabase project and supply its public connection values. Until those values are added and the site is deployed with the redirect URLs configured, the account controls will display a setup message rather than pretending that registration is live.
