# ReCue Site Setup Instructions

## ✅ Done
- Git repo initialized
- Files committed (privacy-policy.html, support.html, index.html)
- Remote configured: `origin` → `https://github.com/kamran0791/recue-site.git`

## 🔧 Manual Steps Required

### 1. Create GitHub Repo
Visit: https://github.com/new

**Settings:**
- Repository name: `recue-site`
- Description: `ReCue app privacy policy and support pages`
- Visibility: **Public**
- ❌ Do NOT initialize with README, .gitignore, or license

Click **Create repository**

### 2. Push Code
```bash
cd ~/.openclaw/workspace/projects/recue-site
git push -u origin main
```

### 3. Enable GitHub Pages
1. Go to: https://github.com/kamran0791/recue-site/settings/pages
2. Under "Source", select:
   - Branch: **main**
   - Folder: **/ (root)**
3. Click **Save**
4. Wait ~1 minute for deployment

### 4. Verify URLs
Once deployed, these URLs should work:
- https://kamran0791.github.io/recue-site/ (redirects to support.html)
- https://kamran0791.github.io/recue-site/support.html
- https://kamran0791.github.io/recue-site/privacy-policy.html

---

## Files Included
- `index.html` - Redirects to support.html
- `support.html` - Support page with contact info
- `privacy-policy.html` - Privacy policy

All ready to go! 🚀
