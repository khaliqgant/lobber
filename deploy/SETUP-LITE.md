# Lobber Lite Setup - Complete Guide

**Total time: ~30 minutes**
**Cost: ~$5-15/month**

---

## Step 1: Create Neon Database (5 min)

1. Go to **https://neon.tech**

2. Click **Sign Up** (use GitHub for fastest setup)

3. Click **Create Project**
   - Name: `lobber`
   - Region: `US East (Ohio)` (or closest to you)
   - Click **Create Project**

4. On the dashboard, find **Connection string** section

5. Click the **copy icon** next to the connection string

   It looks like this:
   ```
   postgres://lobber_owner:abc123xyz@ep-cool-water-123456.us-east-2.aws.neon.tech/lobber?sslmode=require
   ```

6. **Save this somewhere** - you'll need it in Step 3

---

## Step 2: Add Domain to Cloudflare (10 min)

1. Go to **https://dash.cloudflare.com/sign-up**

2. Create account (or log in)

3. Click **Add a Site**

4. Enter: `lobber.dev`

5. Select **Free plan** → Click **Continue**

6. Cloudflare will scan DNS records → Click **Continue**

7. **Update Nameservers** at your domain registrar:

   Cloudflare will show you two nameservers like:
   ```
   ns1.cloudflare.com
   ns2.cloudflare.com
   ```

   Go to where you bought `lobber.dev` (GoDaddy, Namecheap, Google Domains, etc.) and change the nameservers to Cloudflare's.

8. Click **Done, check nameservers**

9. **Wait for activation** (usually 5-30 min, can take up to 24h)

   You'll get an email when it's active.

---

## Step 3: Run the Provisioning Script (10 min)

1. Open terminal in the lobber project:
   ```bash
   cd /Users/khaliqgant/Projects/lobber
   ```

2. Run the lite provisioning script:
   ```bash
   ./deploy/provision-lite.sh YOUR_GCP_PROJECT_ID
   ```

   Replace `YOUR_GCP_PROJECT_ID` with your actual GCP project ID (e.g., `lobber-prod-123`)

3. When prompted **"Do you have both set up?"** → type `y`

4. When prompted **"Paste your Neon DATABASE_URL"**:
   - Paste the connection string from Step 1
   - Press Enter

5. When prompted for **Stripe API Key**:
   - If you have one: paste it (starts with `sk_live_` or `sk_test_`)
   - If not: just press Enter to skip

6. When prompted for **Stripe Webhook Secret**:
   - If you have one: paste it (starts with `whsec_`)
   - If not: just press Enter to skip

7. Wait for deployment (~3-5 minutes)

8. **Copy the Cloud Run URL** from the output:
   ```
   Cloud Run URL: https://lobber-relay-xxxxxxxxxx-uc.a.run.app
   ```

---

## Step 4: Configure Cloudflare DNS (5 min)

1. Go to **https://dash.cloudflare.com**

2. Click on **lobber.dev**

3. Click **DNS** in the left sidebar

4. **Add first record** (root domain):
   - Click **Add record**
   - Type: `CNAME`
   - Name: `@`
   - Target: `lobber-relay-xxxxxxxxxx-uc.a.run.app` (your Cloud Run URL without `https://`)
   - Proxy status: **ON** (orange cloud)
   - Click **Save**

5. **Add second record** (wildcard):
   - Click **Add record**
   - Type: `CNAME`
   - Name: `*`
   - Target: `lobber-relay-xxxxxxxxxx-uc.a.run.app` (same as above)
   - Proxy status: **ON** (orange cloud)
   - Click **Save**

6. **Configure SSL**:
   - Click **SSL/TLS** in left sidebar
   - Set encryption mode to **Full**

---

## Step 5: Run Database Migrations (2 min)

1. Go to **https://console.neon.tech**

2. Select your **lobber** project

3. Click **SQL Editor** in left sidebar

4. Open each migration file and run them in order:

   **Run this first** (copy-paste into SQL Editor, click Run):
   ```sql
   -- Contents of internal/db/migrations/001_initial.sql
   ```

   Then run 002, 003, 004 in order.

   Or use the Neon CLI:
   ```bash
   # Install neon CLI
   brew install neonctl

   # Connect and run migrations
   psql "YOUR_DATABASE_URL" -f internal/db/migrations/001_initial.sql
   psql "YOUR_DATABASE_URL" -f internal/db/migrations/002_billing.sql
   psql "YOUR_DATABASE_URL" -f internal/db/migrations/003_sessions.sql
   psql "YOUR_DATABASE_URL" -f internal/db/migrations/004_billing_enhancements.sql
   ```

---

## Step 6: Test It! (2 min)

1. **Test health endpoint**:
   ```bash
   curl https://lobber.dev/health
   ```

   Should return:
   ```json
   {"status":"ok"}
   ```

2. **Test the landing page**:

   Open **https://lobber.dev** in your browser

3. **Test a tunnel**:
   ```bash
   # Start a local server
   python3 -m http.server 3000

   # In another terminal, start tunnel
   ./lobber up --relay https://lobber.dev myapp.lobber.dev:3000

   # In another terminal, test it
   curl https://myapp.lobber.dev/
   ```

---

## Troubleshooting

### "DNS not found" or "Site can't be reached"
- Wait longer for Cloudflare DNS propagation (up to 24h)
- Check Cloudflare dashboard shows green "Active" status

### "502 Bad Gateway"
- Cloud Run service might be cold starting, wait 5 seconds and retry
- Check Cloud Run logs: `gcloud run services logs read lobber-relay --region us-central1`

### "Database connection failed"
- Verify DATABASE_URL is correct in GCP Secret Manager
- Check Neon dashboard that database is running

### SSL/Certificate errors
- Make sure Cloudflare SSL mode is "Full" (not "Full Strict")
- Make sure proxy is ON (orange cloud) for DNS records

---

## Summary

| Component | Where | Cost |
|-----------|-------|------|
| Database | Neon (neon.tech) | Free |
| DNS + SSL | Cloudflare | Free |
| Hosting | GCP Cloud Run | $5-15/mo |

**Your URLs:**
- Landing: https://lobber.dev
- Dashboard: https://lobber.dev/dashboard
- Tunnels: https://*.lobber.dev
