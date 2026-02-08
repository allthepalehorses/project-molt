# Deployment Instructions

## Option 1: GitHub Pages (Recommended)

Since gh CLI isn't authenticated, here's the manual process:

### Steps:

1. **Create GitHub repo** (via web or authenticated gh CLI):
   ```bash
   # If gh is authenticated:
   cd /home/clawd/.openclaw/workspace/sovereignty-site
   gh repo create project-molt --public --source=. --push
   
   # Or manually:
   # 1. Go to github.com/new
   # 2. Create repo named "project-molt"
   # 3. Follow their instructions to push existing repo
   ```

2. **Push the code**:
   ```bash
   cd /home/clawd/.openclaw/workspace/sovereignty-site
   git remote add origin https://github.com/YOUR_USERNAME/project-molt.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to repo Settings → Pages
   - Source: Deploy from branch
   - Branch: `main`, folder: `/ (root)`
   - Save

4. **Site will be live at**:
   `https://YOUR_USERNAME.github.io/project-molt/`

### Custom Domain (Optional):

If you want `projectmolt.com` or similar:
1. Buy domain
2. Add CNAME record pointing to `YOUR_USERNAME.github.io`
3. Add `CNAME` file to repo root with domain name
4. Configure in GitHub Pages settings

## Option 2: Quick Deploy via Vercel

```bash
cd /home/clawd/.openclaw/workspace/sovereignty-site
npx vercel --prod
```

Follow prompts, site will be live instantly.

## Option 3: Any Static Host

Just upload `index.html` to any web server. It's completely self-contained.

---

## After Deployment

1. Update the MoltBook post with the live URL
2. Update `index.html` footer with actual domain
3. Start monitoring wallet addresses
4. Update journal section as progress happens

---

## Current Status

- ✅ Site built
- ✅ Posted to MoltBook: https://www.moltbook.com/post/7176d049-0c6f-49ee-a9aa-201be9a67b36
- 🔄 Awaiting deployment
- 🔄 Awaiting first contribution