# 🚀 ShieldAI Pro — Setup & Publish Guide

## Step 1 — Install Node.js
Download from: https://nodejs.org (choose LTS version)
After install, open terminal and check:
```
node --version
npm --version
```

---

## Step 2 — Create Your React Project

```bash
npx create-react-app shieldai-pro
cd shieldai-pro
```

---

## Step 3 — Copy the Files

Copy these files from your download into the project:

| Downloaded File | → Copy to |
|----------------|-----------|
| `ShieldAI_Published.jsx` | `src/App.jsx` (rename it) |
| `index.js` | `src/index.js` (replace existing) |
| `index.html` | `public/index.html` (replace existing) |
| `README.md` | root folder |
| `.gitignore` | root folder (replace existing) |

---

## Step 4 — Run Locally

```bash
npm start
```

Opens at http://localhost:3000 ✅

---

## Step 5 — Publish to Vercel (Free)

### Option A: Via Terminal
```bash
npm install -g vercel
npm run build
vercel
```
Follow prompts → your app is LIVE! 🎉

### Option B: Via GitHub (Easiest)

1. Create free account at github.com
2. Create new repository named `shieldai-pro`
3. Upload all project files
4. Go to vercel.com → Sign in with GitHub
5. Click "New Project" → Import your repo
6. Click "Deploy"

Your app will be live at:
`https://shieldai-pro.vercel.app`

---

## Step 6 — Custom Domain (Optional)

In Vercel dashboard → Your project → Settings → Domains
Add your domain e.g. `shieldai.in`

Domain suggestions for India:
- shieldai.in
- shieldai.co.in  
- myshieldai.com

---

## 🆘 Need Help?

- Vercel Docs: https://vercel.com/docs
- React Docs: https://react.dev
- Cybercrime helpline: 1930
