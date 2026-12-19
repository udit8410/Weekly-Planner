# Weekly Planner (PWA)

Mobile + laptop dono par chalne wala planner. Install ho jaata hai (app jaisa), offline khulta hai, aur app band hone par bhi reminder notification aata hai.

- Data har user ke apne device mein save hota hai (login nahi chahiye).
- Phone se laptop data le jaana ho: Settings → Export backup / Import backup.

## Folder structure
```
public/      -> app (index.html, app.js, styles.css, sw.js, manifest, icons)
api/         -> Vercel serverless functions (push reminders)
scripts/     -> VAPID key generator
```

## Step 1 - Code GitHub par daalo
1. github.com par naya repository banao (e.g. `weekly-planner`).
2. Is folder ke andar terminal kholo:
   ```
   git init
   git add .
   git commit -m "Weekly Planner"
   git branch -M main
   git remote add origin https://github.com/<your-username>/weekly-planner.git
   git push -u origin main
   ```
   (`node_modules` aur `.env` automatically ignore ho jaate hain.)

## Step 2 - Vercel par deploy
1. vercel.com par GitHub se login karo.
2. **Add New → Project** → apna `weekly-planner` repo **Import** karo.
3. Framework Preset: **Other** rehne do. Build command / Output settings change mat karo (`vercel.json` already set hai).
4. **Deploy** dabao. 1 minute mein URL mil jaayega (`https://weekly-planner-xxx.vercel.app`).

App ab chalu hai. Reminders (background notification) ke liye Step 3-5 karo.

## Step 3 - Free database (Upstash Redis) jodo
Reminder ke liye server ko users ke notification-subscriptions yaad rakhne padte hain.
1. Vercel project → **Storage** tab → **Create Database** → **Upstash (Redis)** → free plan → Create → Connect to Project.
2. Ye automatically environment variables add kar dega (`KV_REST_API_URL`, `KV_REST_API_TOKEN` ya `UPSTASH_REDIS_REST_*`). App dono names samajhta hai.

## Step 4 - Notification keys (VAPID) banao
Apne computer par (Node.js installed ho):
```
npm install
npm run vapid
```
Output mein 3 values aayengi: `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `CRON_SECRET`.

Vercel → Project → **Settings → Environment Variables** mein ye add karo (Production + Preview + Development):

| Name | Value |
|---|---|
| `VAPID_PUBLIC_KEY` | output se |
| `VAPID_PRIVATE_KEY` | output se (kisi ko mat batana) |
| `VAPID_SUBJECT` | `mailto:aapka-email@example.com` |
| `CRON_SECRET` | output se |

Phir **Deployments → latest → ⋯ → Redeploy** karo (env variables redeploy ke baad hi lagte hain).

## Step 5 - Har minute reminder check ka trigger lagao
Vercel free (Hobby) plan mein cron sirf din mein 1 baar chalta hai, isliye free external cron use karo:
1. cron-job.org par free account banao.
2. **Create cronjob**:
   - URL: `https://<your-app>.vercel.app/api/cron`
   - Schedule: **every 5 minutes** (ya every 1 minute)
   - Advanced → Headers: `Authorization` = `Bearer <CRON_SECRET>`
     (header na lag sake to URL aise bhi chalega: `https://<your-app>.vercel.app/api/cron?key=<CRON_SECRET>`)
3. Save. "Test run" karo - response `{"subscribers":0,"sent":0}` jaisa aana chahiye.

(Vercel Pro plan ho to `vercel.json` mein `"crons": [{"path":"/api/cron","schedule":"* * * * *"}]` add kar sakte ho.)

## Step 6 - Phone/Laptop par install + reminders on
- **Android (Chrome):** site kholo → menu → *Install app*.
- **iPhone (Safari):** site kholo → Share → *Add to Home Screen* → Home Screen icon se app kholo. (Push sirf iOS 16.4+ aur Home Screen app mein chalta hai.)
- **Laptop (Chrome/Edge):** address bar mein install icon.

App mein **Settings → Reminders** on karo → *Allow* dabao → time set karo → **Send test notification** dabao. Notification aa gaya = sab sahi.

## Local test (optional)
```
npm install
npx vercel dev
```
(`.env.example` ko `.env.local` naam se copy karke values bharo.)

## Troubleshooting
- *"Background push isn't set up"* dikhe → Step 3/4 ke env variables check karo aur Redeploy karo.
- Test notification nahi aaya → browser mein notifications Allow hain? iPhone par Home Screen se khola?
- Reminder late aata hai → cron-job.org ka interval kam karo (1-5 min).
- App update ke baad purana dikhe → ek baar refresh karo; service worker network-first hai, naya version khud le aata hai.
