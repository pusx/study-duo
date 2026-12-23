# Study Duo: deploy on Vercel

1. Upload this folder to a new GitHub repository (keep `api/data.js` inside `api`).
2. In Vercel: Add New > Project > import the repo. Framework preset: Other. Deploy.
3. In the project's Storage tab, add an Upstash Redis database and connect it to the project.
4. In Settings > Environment Variables add:
   - PASS_1: your passcode (long, 8+ characters)
   - PASS_2: your friend's passcode (different)
   - NAME_1: e.g. Asha (IELTS)
   - NAME_2: e.g. Ravi (UPSC)
   - TIMEZONE (optional, default Asia/Kolkata)
   - ANTHROPIC_API_KEY (optional, paid: turns on the AI recap)
5. Redeploy (Deployments > latest > Redeploy).
6. Open the site, enter your passcode, and save a test entry. Ask your friend to do the same.

Past days cannot be edited from the site. A day ends at 3 AM.
