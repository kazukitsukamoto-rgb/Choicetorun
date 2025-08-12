# Choice to Run - HTML Version 🏃‍♂️

A standalone HTML/CSS/JavaScript version of the Choice to Run PWA. No build process required!

## ✨ Features

- **📱 Pure HTML/CSS/JS** - No frameworks, no build process
- **🛰️ GPS Geofencing** - Automatic lap detection within 12m radius
- **💾 Local Storage** - All data stored in browser
- **🎨 Modern Design** - Glass morphism with animated backgrounds
- **📲 PWA Ready** - Install on mobile devices
- **🔄 Offline First** - Works without internet connection

## 🚀 Quick Start

### Option 1: Local File
1. Download all files
2. Open `index.html` in any modern browser
3. Allow location access when prompted
4. Start racing! 🏃‍♂️

### Option 2: Simple HTTP Server
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js
npx serve . -p 8000

# PHP
php -S localhost:8000
```

Then open: http://localhost:8000

## 📁 File Structure

```
html-version/
├── index.html          # Complete app in one file
├── manifest.json       # PWA manifest
├── sw.js              # Service worker
├── icons/             # PWA icons
│   ├── icon-192.png
│   └── icon-512.png
└── README.md          # This file
```

## 🔧 Configuration

Edit the GPS coordinates in `index.html`:

```javascript
const START = { lat: 1.307680555, lng: 103.79795833 }; // Your start point
const ENTER_RADIUS_M = 12;        // Detection radius
const EXIT_RADIUS_M = 20;         // Exit radius
const ACCURACY_MAX_M = 25;        // Required GPS accuracy
const MIN_LAP_INTERVAL_MS = 1 * 60 * 1000;  // 1 minute between laps
const MIN_AWAY_DISTANCE_M = 100;  // Must move this far away
```

## 🌐 Deployment

### GitHub Pages
1. Create a new repository
2. Upload all files to the repository
3. Enable GitHub Pages in Settings → Pages
4. Your app will be live at: `https://username.github.io/repo-name`

### Any Web Server
- Upload files to any web server
- Ensure HTTPS for GPS access and PWA features
- No special server configuration needed

### Netlify/Vercel
- Drag and drop the folder
- Instant deployment with HTTPS

## 📱 PWA Installation

### iOS Safari
1. Open the app in Safari
2. Tap Share button
3. Scroll down and tap "Add to Home Screen"
4. Tap "Add" to install

### Android Chrome
1. Open the app in Chrome
2. Tap the menu (three dots)
3. Tap "Add to Home screen"
4. Follow the prompts to install

### Desktop Chrome
1. Look for the install icon in the address bar
2. Click it and follow prompts
3. The app will appear in your applications

## 🎯 How It Works

### Page Navigation
- **Home**: Welcome screen with course selection
- **Setup**: Registration form (name, course, category)
- **Run**: Main lap counting with GPS tracking
- **Results**: Race summary and statistics

### GPS Tracking
- Uses `navigator.geolocation.watchPosition()`
- Calculates distance to start point using Haversine formula
- Hysteresis prevents accidental triggers (12m enter, 20m exit)
- Accuracy filtering ensures reliable GPS data

### Anti-Cheat Features
- **1-minute cooldown** between laps
- **Must travel 100m away** and return
- **8-second double-tap protection**
- **GPS accuracy validation** (<25m)

### Data Storage
All data stored in `localStorage`:
- `ctr:name` - Runner name
- `ctr:course` - Selected course
- `ctr:category` - Runner category
- `ctr:laps` - Current lap count
- `ctr:lastLapAt` - Timestamp of last lap
- `ctr:endedAt` - Race end timestamp

## 🛠️ Browser Support

- ✅ Chrome 60+ (Desktop/Mobile)
- ✅ Safari 11+ (Desktop/Mobile)
- ✅ Firefox 55+
- ✅ Edge 79+

## 🎨 Customization

### Colors
Edit CSS custom properties in `index.html`:
```css
:root {
  --bg: #000;              /* Background */
  --text: #fff;            /* Text color */
  --accent: #00e676;       /* Primary green */
  --warn: #ffea00;         /* Warning yellow */
}
```

### App Info
Update PWA details in `manifest.json`:
```json
{
  "name": "Your App Name",
  "short_name": "YourApp",
  "theme_color": "#your-color"
}
```

## 🐛 Troubleshooting

### GPS Not Working
- Ensure HTTPS (required for GPS)
- Check browser location permissions
- Try the "Enable Location" button
- GPS accuracy depends on device/environment

### PWA Not Installing
- Requires HTTPS (except localhost)
- Check manifest.json is valid
- Ensure service worker is registered
- Try different browser

### App Not Loading Offline
- Service worker must be registered first
- Visit pages while online to cache them
- Check browser dev tools → Application → Service Workers

## 📄 License

MIT License - Perfect for race events and personal use!

---

**Simple. Fast. No dependencies. Ready to race! 🏁**