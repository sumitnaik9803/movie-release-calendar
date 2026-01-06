# 🎬 Movie Release Calendar - Quick Deployment Guide

## 🚀 Deploy to GitHub Pages in 5 Minutes

### Prerequisites
- GitHub account (free at [github.com](https://github.com))
- Your TMDB API key (free at [themoviedb.org](https://www.themoviedb.org/settings/api))

### Step-by-Step Deployment

#### 1️⃣ Create Repository
```bash
# If you have Git installed locally:
cd "d:\VS Extra\Movie Release Calender"
git init
git add .
git commit -m "Initial commit: Movie Release Calendar"
```

Or use GitHub web interface:
1. Go to [github.com/new](https://github.com/new)
2. Repository name: `movie-release-calendar`
3. Make it Public
4. Click "Create repository"

#### 2️⃣ Upload Files
**Via GitHub Web:**
1. Click "uploading an existing file"
2. Drag all files from this folder
3. Click "Commit changes"

**Via Git Command Line:**
```bash
git remote add origin https://github.com/YOUR_USERNAME/movie-release-calendar.git
git branch -M main
git push -u origin main
```

#### 3️⃣ Enable GitHub Pages
1. Go to repository Settings
2. Click "Pages" in left sidebar
3. Under "Source": Select "main" branch
4. Click "Save"
5. Wait 2-3 minutes for deployment

#### 4️⃣ Access Your Site
Your live URL will be:
```
https://YOUR_USERNAME.github.io/movie-release-calendar/
```

### 📱 Bookmark Setup

#### Chrome/Brave:
1. Visit your GitHub Pages URL
2. Press `Ctrl + D` (Windows) or `Cmd + D` (Mac)
3. Save to Bookmarks Bar

#### Create Desktop Shortcut:
1. Right-click on desktop → New → Shortcut
2. Enter your GitHub Pages URL
3. Name it "Movie Calendar"
4. Double-click to open instantly!

### 🔑 First Time Setup
1. Open your GitHub Pages URL
2. You'll see API key input
3. Enter your TMDB API key
4. Click "Save API Key"
5. Calendar loads automatically!

Your API key is saved in browser localStorage - you only need to enter it once per browser.

## 🎯 Quick Commands

### Test Locally (Optional)
```bash
# Install http-server globally
npm install -g http-server

# Run local server
http-server -p 8080

# Open http://localhost:8080 in browser
```

### Update Calendar
Just click the 🔄 Update button on the page!

### Update Deployment
After making changes:
```bash
git add .
git commit -m "Update calendar"
git push
```
Changes go live in 1-2 minutes.

## 📋 Checklist

- [ ] GitHub account created
- [ ] TMDB API key obtained
- [ ] Repository created
- [ ] Files uploaded
- [ ] GitHub Pages enabled
- [ ] Site is live
- [ ] API key configured
- [ ] Bookmark created
- [ ] Desktop shortcut created (optional)

## 🎊 You're Done!

Access your calendar anytime from your bookmark or shortcut. No need to open VS Code!

## 💡 Tips

- **Mobile Access**: Save as bookmark on phone too
- **Share**: Send GitHub Pages URL to friends
- **Update Weekly**: Click Update button for latest movies
- **Customize**: Edit index.html and push changes anytime

---

Need help? Check README.md for detailed documentation!
