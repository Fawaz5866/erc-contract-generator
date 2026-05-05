# ERC Contract Generator

A bilingual contract generation dashboard for ERC digital events (Arabic / English).

## How it works
1. Upload base contracts (Devotam Agreement, ERC Committed Services, ERC Framework Services)
2. Upload policy documents (Procurement Policy, Localisation Requirements, Local Content Policy, Tech Roadmap)
3. Fill in contract details
4. Copy the generated prompt → paste into Claude with all documents attached → get your full bilingual contract

No API key required. Works with any Claude.ai individual account.

---

## Deploy to Vercel (step by step)

### Step 1 — Create a GitHub account (if you don't have one)
Go to https://github.com and sign up for free.

### Step 2 — Create a new GitHub repository
1. Click the **+** icon at the top right → **New repository**
2. Name it: `erc-contract-generator`
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload the files
1. In your new repository, click **Add file → Upload files**
2. Upload these two files/folders exactly as structured:
   - `vercel.json` (in the root)
   - `public/index.html` (inside a folder called `public`)
3. Click **Commit changes**

### Step 4 — Deploy to Vercel
1. Go to https://vercel.com and sign up with your GitHub account
2. Click **Add New Project**
3. Select your `erc-contract-generator` repository
4. Click **Deploy** — no settings need changing
5. Vercel gives you a live URL like `https://erc-contract-generator.vercel.app`

### That's it!
Your dashboard is live. Share the URL with anyone who needs to generate ERC contracts.
Every time you push changes to GitHub, Vercel redeploys automatically.
