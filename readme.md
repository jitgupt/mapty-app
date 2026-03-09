# 🗺️ Mapty - Map Your Workouts

A modern, interactive web application for tracking and visualizing your fitness workouts on an interactive map. Log your running and cycling activities, save them locally in your browser, and see all your workouts on a beautiful map interface.

## 🚀 Live Demo

**[Launch Mapty App](https://map-my-workouts.netlify.app/)** — https://map-my-workouts.netlify.app/

## ✨ Features

- **📍 Interactive Map Integration**: Uses Leaflet.js to display an interactive map with your current location
- **🏃 Dual Workout Tracking**: Support for both Running and Cycling workouts
- **💾 Local Storage**: All workouts are automatically saved to your browser's local storage
- **🎯 Auto-Location Detection**: Automatically detects your current geographic position using Geolocation API
- **📊 Detailed Metrics**:
  - **Running**: Distance, Duration, Cadence (steps/min), and Pace (min/km)
  - **Cycling**: Distance, Duration, Speed (km/h), and Elevation Gain (meters)
- **🔍 Workout Navigation**: Click on workouts in the list to center the map on that location
- **✏️ Form Validation**: Automatic field switching based on workout type selection

## 🎮 How to Use

1. **Open the App**: Open `index.html` in your web browser
2. **Grant Location Access**: Allow the browser to access your current location when prompted
3. **Click on the Map**: Click anywhere on the map to start logging a workout
4. **Select Workout Type**: Choose between "Running" or "Cycling" from the dropdown
5. **Enter Workout Details**:
   - Enter the **Distance** in kilometers
   - Enter the **Duration** in minutes
   - For Running: Enter your **Cadence** (steps per minute)
   - For Cycling: Enter the **Elevation Gain** in meters
6. **Submit**: Click "OK" to save the workout
7. **View Workouts**: Your workout will appear in the sidebar list and as a marker on the map

## 🛠️ Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Responsive styling with Flexbox and CSS Grid
- **JavaScript (ES6+)**: Vanilla JavaScript with Object-Oriented Programming (OOP)
- **Leaflet.js**: Interactive map library
- **OpenStreetMap**: Free tile layer for map rendering
- **Browser APIs**:
  - Geolocation API for location detection
  - Local Storage API for data persistence

## 🏗️ Project Structure

```
mapty-app/
├── index.html      # Main HTML file
├── script.js       # Core application logic
├── style.css       # Styling and layout
├── other.js        # Additional utilities
├── logo.png        # Application logo
├── icon.png        # Favicon
└── readme.md       # This file
```

## 💻 Classes & Architecture

### Workout Classes (OOP Design)
- **Workout**: Base class for all workouts
  - Properties: coords, distance, duration, date, id
  - Methods: click(), _setDescription()

- **Running** (extends Workout)
  - Additional Properties: cadence
  - Methods: calcPace()

- **Cycling** (extends Workout)
  - Additional Properties: elevationGain
  - Methods: calcSpeed()

### App Class
Main application controller managing:
- Map initialization and rendering
- Workout creation and storage
- User interactions
- Local storage operations

## 📋 Browser Requirements

- Modern browser with:
  - ES6+ JavaScript support
  - Geolocation API support
  - Local Storage support
  - HTTPS (required for Geolocation on production)

## 🌐 APIs Used

- **Leaflet.js**: Open-source JavaScript library for interactive maps
- **OpenStreetMap**: Free mapping data
- **Geolocation API**: Access user's device location

## 📝 Notes

- Workouts are stored locally in your browser and persist between sessions
- Your location is only used to center the initial map view
- No data is sent to any server - everything stays on your device
- The app works offline after the initial map tile layers are cached

## 🚀 Future Enhancements

Potential feature additions:
- Weather integration for workouts
- Social sharing of workout routes
- Workout statistics and analysis
- Export workout data to CSV/JSON
- Support for additional workout types (swimming, hiking, etc.)
- Distance radius filtering

## 📄 License

This project is open source and available for personal and educational use.

---

**Happy tracking! 🏃‍♂️🚴‍♀️**
