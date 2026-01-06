# 🎬 Movie Release Calendar

A beautiful, dynamic movie release calendar showing Indian and Hollywood movie releases. View upcoming movies with posters, manage your watchlist, and stay updated with the latest releases!

![Movie Calendar](https://img.shields.io/badge/Status-Active-success)
![GitHub Pages](https://img.shields.io/badge/Deployment-GitHub%20Pages-blue)

## ✨ Features

- 📅 **Dynamic Calendar View** - Month-by-month navigation
- 🎥 **Movie Posters** - Visual display with high-quality posters
- 🌍 **Multi-Region Support** - Indian (IN) and Hollywood (US) movies
- 🔄 **Auto-Update** - Refresh button to get latest releases
- ❌ **Hide Movies** - Cross out movies you're not interested in
- 🗑️ **Hidden Movies List** - Separate tab to manage hidden movies
- 💾 **Local Storage** - Your preferences are saved
- 📱 **Responsive Design** - Works on all devices
- 🎨 **Beautiful UI** - Modern, Netflix-inspired design
- 📊 **Smart Display** - Handles multiple movies per day elegantly

## 🚀 Quick Start

### Option 1: Access via GitHub Pages (Recommended)

Once deployed, simply bookmark: `https://YOUR_USERNAME.github.io/movie-release-calendar/`

### Option 2: Run Locally

1. Download `index.html`
2. Open it in your browser
3. Bookmark the file location

## 📝 Setup Instructions

### Step 1: Get TMDB API Key (Free)

1. Go to [https://www.themoviedb.org/signup](https://www.themoviedb.org/signup)
2. Create a free account
3. Go to [https://www.themoviedb.org/settings/api](https://www.themoviedb.org/settings/api)
4. Request an API key (choose "Developer" option)
5. Copy your API Key v3

**API Limits:** 10,000 requests per day (more than enough!)

### Step 2: Deploy to GitHub Pages

1. **Create a GitHub Account** (if you don't have one)
   - Go to [github.com](https://github.com)
   - Sign up for free

2. **Create a New Repository**
   - Click "+" in top right → "New repository"
   - Name it: `movie-release-calendar`
   - Set as "Public"
   - Check "Add a README file"
   - Click "Create repository"

3. **Upload Files**
   - Click "Add file" → "Upload files"
   - Drag and drop `index.html`
   - Click "Commit changes"

4. **Enable GitHub Pages**
   - Go to repository "Settings"
   - Scroll to "Pages" in left sidebar
   - Under "Source", select "main" branch
   - Click "Save"
   - Wait 2-3 minutes

5. **Access Your Site**
   - Your site will be at: `https://YOUR_USERNAME.github.io/movie-release-calendar/`
   - Bookmark this URL!

### Step 3: Configure API Key

1. Open your GitHub Pages URL
2. Enter your TMDB API key in the input field
3. Click "Save API Key"
4. Done! Your calendar will load automatically

## 🎯 How to Use

### Basic Navigation
- **Month Navigation**: Use ← Prev / Next → buttons
- **Update Button**: Click 🔄 to refresh movie data
- **Filter Regions**: Toggle between All/Indian/Hollywood

### Managing Movies
- **View Details**: Click on any movie to see full details
- **Hide Movie**: Click the × button on a movie card
- **Restore Movies**: Go to "Hidden Movies" tab and click "Restore"

### Calendar Features
- **Today's Date**: Highlighted in yellow
- **Movie Count**: Shows number of releases per day
- **Expand View**: Click "+ X more" to see all movies for a day
- **Movie Posters**: Hover to see more details

## 🎨 Visual Enhancements

### Color Scheme
- Netflix-inspired red and black theme
- Gold accents for highlights
- Smooth transitions and animations

### Smart Display
- Shows up to 3 movies per day in calendar view
- Expand button for days with more movies
- Modal popup for detailed view
- Responsive grid layout

### Poster Display
- High-quality movie posters
- Fallback placeholder for missing posters
- Hover effects and animations

## 💡 Pro Tips

1. **Bookmark Your Page** - Add to browser favorites for instant access
2. **Weekly Check** - Click Update button once a week to stay current
3. **Filter by Region** - Use filters to focus on specific movie industries
4. **Hide Watched Movies** - Keep your calendar clean by hiding movies you've seen
5. **Mobile Friendly** - Access from your phone on the go

## 🔧 Customization

### Change Regions
Edit line 511-512 in `index.html`:
```javascript
const regions = currentFilter === 'all' ? ['IN', 'US'] : [currentFilter];
```
Add more regions like: `['IN', 'US', 'GB', 'FR']`

### Adjust Display Limit
Edit line 591 in `index.html`:
```javascript
const visibleMovies = dayMovies.slice(0, 3); // Change 3 to any number
```

### Change Colors
Modify CSS variables at the top of `index.html` (lines 12-24):
```css
--primary: #e50914;  /* Main color */
--accent: #f5c518;   /* Highlight color */
```

## 🐛 Troubleshooting

**Calendar not loading?**
- Check if you entered the correct API key
- Open browser console (F12) to see errors
- Verify your internet connection

**No movies showing?**
- Click the Update button
- Try different month/region filters
- Check if TMDB API is working: [status.themoviedb.org](https://status.themoviedb.org)

**Posters not loading?**
- Some movies may not have posters yet
- Fallback placeholder will show instead

## 📊 Data Source

- **TMDB (The Movie Database)** - Comprehensive movie database
- **Coverage**: Worldwide movie releases
- **Update Frequency**: Real-time data
- **API Documentation**: [developers.themoviedb.org](https://developers.themoviedb.org)

## 🌟 Future Enhancements

- [ ] TV Shows support
- [ ] Trailer integration
- [ ] Rating filter
- [ ] Genre filtering
- [ ] Export to calendar apps
- [ ] Notification system
- [ ] User ratings and reviews

## 📄 License

Free to use and modify for personal purposes.

## 🤝 Contributing

Feel free to fork and improve! Suggestions welcome.

## 💬 Support

Having issues? Check the troubleshooting section or open an issue on GitHub.

---

**Made with ❤️ for movie enthusiasts**

Enjoy your movie calendar! 🍿🎬
