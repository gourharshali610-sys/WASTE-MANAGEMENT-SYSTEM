[SETUP (1).md](https://github.com/user-attachments/files/36115237/SETUP.1.md)
# Smart AI Waste Segregation, Automated Sorting & Audit System — Detailed Setup Guide

> This is the full setup reference (Supabase, EmailJS, ESP32, deployment). For a quick overview and a 5-minute start, see the main [README](../README.md).

*Smarter Bins, Cleaner Tomorrow.*

Website + host dashboard for a college IoT minor project (ESP32-CAM, IR proximity sensor, HC-SR04 ultrasonic sensor, servo sorting mechanism).

**Stack:** React 18 + Vite + TypeScript · Tailwind CSS · Lucide icons · Recharts · Supabase (Auth with email OTP, PostgreSQL, Row Level Security, Edge Function).

---

## 1. What works without any setup

After `npm install && npm run dev` you immediately get the public site: Home, How It Works, Features, Project Video, About, Individual Login/Home and the 404 page.

The **Host Login** needs Supabase (below). Until it is configured the page shows a clear *“not configured”* message and **never pretends a code was sent**.

## 2. Install and run

Requires Node.js 18+.

```bash
npm install
cp .env.example .env     # then fill in the values (section 4)
npm run dev              # http://localhost:5173
npm run build            # production build → dist/
npm run preview          # test the production build locally
```

**Want to show the dashboard layout before Supabase is ready?** Put `VITE_DEMO_MODE=true` in `.env`. A *“Preview dashboard with demo data”* button then appears on the Host Login page. Everything is labelled **DEMO DATA**, there is no login, and the button disappears automatically once Supabase is configured.

## 3. Project video

* Your video is already at `public/videos/project-demo.mp4` with `public/poster.jpg` as the cover image. (The “Smart India Hackathon 2026” heading was removed from the opening title card.)
* To use a different file: copy it into `public/videos/` and change `mp4Src` in `src/config/project.ts` (e.g. `"/videos/my-video.mp4"`). Paths start with `/`, without `public`.
* To use YouTube instead: set `youtubeId` in the same file to the 11-character ID (the part after `v=`).
* The video never autoplays; it starts only when the visitor presses play.

## 4. Supabase setup (authentication, database, access)

1. **Create a project** at <https://supabase.com> → New project.
2. **Copy the keys**: Project Settings → API → copy *Project URL* and the *anon/public* key into `.env` as `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`. (Never put the `service_role` key in `.env` or in any frontend file.)
3. **Create the tables and security rules**: SQL Editor → paste all of `supabase/schema.sql` → Run.
4. **Configure email OTP** (Authentication section of the dashboard):
   * *Sign In / Providers → Email*: enabled, and keep **“Allow new users to sign up” ON**. Individual Login creates a normal visitor account for any email that verifies a code. That is safe: visitor accounts are *not* in `host_users`, so the database returns them no private data. (Host Login itself never creates accounts.)
   * *Email OTP expiration*: set to something short, e.g. `600` seconds (10 minutes).
   * *Email Templates*: **both “Magic Link” (existing users, e.g. hosts) and “Confirm sign up” (new visitors) must contain the code.** Paste this into each:
     ```html
     <h2>Your Smart AI Waste Segregation, Automated Sorting & Audit System login code</h2>
     <p>Enter this 6-digit code: <strong>{{ .Token }}</strong></p>
     <p>It expires soon. If you did not request it, ignore this email.</p>
     ```
     (If the template only has `{{ .ConfirmationURL }}`, users get a link instead of a code.)
   * *SMTP Settings*: **configure a custom SMTP provider** (Resend, Brevo, SendGrid, or a Gmail app password). Supabase’s built-in email service is only for testing: it allows very few emails per hour and, by default, only to your own team’s addresses, so real hosts may never receive the code. Keep the SMTP password in Supabase’s settings only.
   * *Rate Limits*: keep the defaults or lower them. Supabase also enforces a per-user wait (about 60 s) between OTP emails, and the app shows a matching 60 s “Resend” cooldown.
5. **Authorize your hosts** (email verification alone does *not* grant access):
   * Authentication → Users → *Add user → Create new user*: enter the host email, tick **Auto Confirm User**.
   * Then run the first statement in `supabase/setup_examples.sql` (replace the email) to add that user to `host_users`.
   * To revoke access later: `delete from public.host_users where email = '…';`
6. **Allowed URLs**: Authentication → URL Configuration → set *Site URL* to your deployed address (and `http://localhost:5173` under *Redirect URLs* for local testing).

### How host security works

| Layer | What it does |
|---|---|
| `signInWithOtp({ shouldCreateUser:false })` | Only accounts you created can receive a code. |
| `host_users` table + `is_host()` | An account must be explicitly listed to be a host. |
| **Row Level Security** on `bins`, `readings`, `sort_events`, `alerts` | The database itself returns **no rows** to anyone who is not a host — even if someone calls the API directly or edits the frontend. |
| `sort_summary()` function | Also checks `is_host()` before returning anything. |
| `devices` table | No read policy at all; device key hashes are never visible to browsers. |
| Writes | Browsers have no write access. Only the Edge Function (server-side, service-role key) writes sensor data. |
| Frontend route guard | Only improves the experience (redirects, messages). It is **not** the security boundary. |

**Individual Login** also uses an emailed 6-digit code (any email address). A verified visitor can open the public Individual pages only. Without Supabase the page shows a setup message; with `VITE_DEMO_MODE=true` it uses a clearly labelled **demo code shown on screen** (no email is sent) so you can try the flow offline.

### Individual Login emails via EmailJS (no Supabase needed for visitors)

1. Create a free account at <https://www.emailjs.com>.
2. **Email Services → Add New Service** → choose Gmail → connect your Gmail. Copy the **Service ID**.
3. **Email Templates → Create New Template**. Set *To Email* to `{{to_email}}`, *Subject* to `Your {{app_name}} login code`, and the body to:
   ```
   Your {{app_name}} login code is: {{otp_code}}
   It expires in {{expiry_minutes}} minutes. If you did not request it, ignore this email.
   ```
   Save and copy the **Template ID**.
4. **Account → General** → copy the **Public Key**.
5. Put the three values in `.env` as `VITE_EMAILJS_SERVICE_ID`, `VITE_EMAILJS_TEMPLATE_ID`, `VITE_EMAILJS_PUBLIC_KEY`, then restart `npm run dev`.

Good to know: the free plan allows about 200 emails per month. EmailJS sends mail from the browser, so the visitor code is checked in the browser too. That is acceptable only because Individual access opens **public pages** — it is *not* used for the Host dashboard, which stays on Supabase server-side verification.

## 5. Connect your ESP32 (real sensor data)

1. **Register your bins** and **device** with `supabase/setup_examples.sql` (sections B and C). Measure `depth_cm` (sensor → empty floor) and `full_distance_cm` (sensor → surface when you consider it full) with a ruler.
2. **Deploy the ingest function** (needs the [Supabase CLI](https://supabase.com/docs/guides/cli)):
   ```bash
   supabase login
   supabase link --project-ref <your-project-ref>
   supabase functions deploy ingest-reading --no-verify-jwt
   ```
   `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are injected into the function automatically — you do not copy them anywhere.
3. **Flash the example sketch** `firmware/esp32_ingest/esp32_ingest.ino` (copy `secrets.h.example` → `secrets.h` and fill it in). **Note:** the HC-SR04 ECHO pin outputs 5 V — use a voltage divider before the ESP32 pin.
4. Open the dashboard: the bin should switch from *Offline* to a live fill level. The full API (including how to send `waste_category` from your classifier) is in `docs/IOT_API.md`.

Until a device reports, the dashboard shows an empty state (or clearly labelled demo data if you choose to preview). It never invents readings, weights or alerts.

## 6. Make the website match your real hardware

Open `src/config/project.ts`. Each feature has a `maturity` of `"working"`, `"prototype"` or `"planned"` and shows as a badge. **Set these honestly** — they are defaults, not facts about your build. You can also edit the team name, objectives, hardware list and limitations there.

## 7. Deploy

**Vercel or Netlify** (both free tiers work):
1. Push the project to GitHub (`.env` is already git-ignored).
2. Import the repo; build command `npm run build`, output directory `dist`.
3. Add the environment variables `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` (and optionally `VITE_CONTACT_EMAIL`). Keep `VITE_DEMO_MODE=false`.
4. Single-page-app routing is already configured (`vercel.json` / `public/_redirects`); `vercel.json` also adds basic security headers.
5. Put the deployed URL into Supabase → Authentication → URL Configuration → *Site URL*.

## 8. External configuration checklist

- [ ] Supabase project created; URL + anon key in `.env` / hosting env vars
- [ ] `supabase/schema.sql` executed
- [ ] Email provider enabled, signups disabled, OTP expiry set, **Magic Link template contains `{{ .Token }}`**
- [ ] **Custom SMTP** configured
- [ ] Host user created (auto-confirmed) and added to `host_users`
- [ ] Device + bins registered; `ingest-reading` function deployed
- [ ] ESP32 flashed with `secrets.h`
- [ ] `src/config/project.ts` reviewed for honest feature status, team name and video
- [ ] Contact email set (optional, `VITE_CONTACT_EMAIL`)

## 9. Test checklist

1. Home → every nav link scrolls/navigates; mobile menu opens and closes (Esc works).
2. Video: poster shows, no autoplay, play button starts it.
3. Individual Login: invalid email shows an error; any valid email receives a code; after the correct code `/individual` opens; a visitor who opens `/host-dashboard` sees “Not authorised as a host”.
4. Host Login with an authorised email: code arrives, 6 digits verify, dashboard opens; wrong code shows an error; Resend is disabled for 60 s; Change email returns to step 1.
5. Host Login with a verified-but-unlisted account: *“not authorised”* message, no dashboard.
6. Dashboard: Logout returns to Host Login; refreshing the page keeps the session; direct URL access after logout redirects.
7. Unplug the ESP32: the bin turns **Offline** after `offline_after_seconds`.

## 10. Project layout

```
public/videos/project-demo.mp4   your project video (heading removed)
src/config/project.ts            all editable website content
src/context/AuthContext.tsx      individual + host auth logic
src/pages/                       Home, About, logins, dashboard, 404
src/components/                  navbar, footer, video player, OTP input, dashboard panels
src/lib/                         data sources (live + demo), status logic, CSV export
supabase/schema.sql              tables, RLS policies, helper functions
supabase/setup_examples.sql      host / device / bin setup statements
supabase/functions/ingest-reading  server-side device endpoint
firmware/esp32_ingest/           example ESP32 sketch
docs/IOT_API.md                  device API reference
```
