# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a **vanilla JavaScript weather application** built with modern ES6+ features, no frameworks or build tools. It provides real-time weather data, forecasts, and location-based weather information using the Open-Meteo API (free, no API key required).

## Development Commands

### Running the Application
Since this is a client-side only application, use a local web server:

```bash
# Python 3
python -m http.server 8000

# Python 2  
python -m SimpleHTTPServer 8000

# Node.js
npx http-server

# VS Code Live Server extension (recommended for development)
# Right-click index.html -> "Open with Live Server"
```

Then navigate to `http://localhost:8000`

### Testing and Development
```bash
# Open browser dev tools for debugging
# The app provides development helpers at window.WeatherAppDev when running on localhost

# Clear app cache and storage for testing
# In browser console: WeatherAppDev.clearCache(); WeatherAppDev.clearStorage();

# Test error handling
# In browser console: WeatherAppDev.testError();
```

## Architecture Overview

### Module Structure
The application follows a **modular vanilla JS architecture** with clear separation of concerns:

- **`config.js`**: Central configuration including API endpoints, weather codes, DOM element IDs, and constants
- **`utils.js`**: Pure utility functions grouped by purpose (formatting, units, DOM, storage, API helpers)  
- **`api.js`**: Weather API integration with caching, error handling, and data processing
- **`ui.js`**: DOM manipulation, event handling, and UI state management
- **`app.js`**: Application initialization, lifecycle management, error handling, and development tools

### Data Flow
1. **App Initialization**: `app.js` → `UI.init()` → `loadDefaultWeather()`
2. **User Search**: Search input → `WeatherAPI.searchCities()` → Display suggestions
3. **Weather Loading**: City selection → `WeatherAPI.getWeatherForCity()` → Process data → `UI.updateWeatherDisplay()`
4. **Geolocation**: Location button → `navigator.geolocation` → `WeatherAPI.getWeatherForCurrentLocation()`

### Key Architectural Patterns
- **Configuration-driven**: All constants, element IDs, and settings centralized in `CONFIG`
- **Utility-first**: Common functions abstracted into reusable utilities  
- **Error boundaries**: Global error handlers and graceful degradation
- **Caching layer**: API responses cached with TTL (10 minutes default)
- **Event-driven UI**: Debounced search, responsive unit switching
- **Local storage persistence**: User preferences and last location saved

## API Integration

### Open-Meteo API Usage
- **Geocoding endpoint**: City search and coordinate lookup
- **Weather endpoint**: Current conditions, hourly (24h), and daily forecasts (7 days)
- **No API key required**: Free tier with high reliability
- **Automatic timezone handling**: API returns data in local timezone

### Data Processing Pipeline
1. Raw API data → `WeatherAPI.processWeatherData()` 
2. Structured data format with validation
3. Unit conversion applied in `Utils.format.*` functions
4. Cached with timestamp for performance

## UI State Management

### State Modes
- **Loading**: Spinner displayed during API calls
- **Error**: User-friendly error messages with retry functionality  
- **Content**: Weather data with current/hourly/daily forecasts
- **Search**: Autocomplete suggestions with keyboard navigation

### Unit System
- Toggle between Celsius/Fahrenheit affects all temperature displays
- Automatic conversion of wind speed (km/h ↔ mph), pressure (hPa ↔ inHg), visibility
- Preference saved to localStorage

### Responsive Behavior
- Mobile-first CSS with desktop enhancements
- Touch-friendly interface elements
- Automatic dark mode based on system preference

## Local Storage Usage

### Stored Data
```javascript
// User preferences
PREFERRED_UNIT: 'celsius' | 'fahrenheit'

// Last location for app restart
LAST_LOCATION: {
    type: 'city' | 'coordinates', 
    name?: string,
    latitude?: number,
    longitude?: number
}

// API response caching (handled automatically)
WEATHER_CACHE: { [key]: { data, timestamp } }
```

## Error Handling Strategy

### Levels of Error Handling
1. **API Level**: Network timeouts, HTTP errors, malformed responses
2. **Application Level**: Initialization failures, critical errors  
3. **UI Level**: User-facing error messages, graceful degradation
4. **Global Level**: Uncaught exceptions and promise rejections

### Error Recovery
- Automatic retry mechanisms for temporary failures
- Fallback to default city if geolocation fails
- Cache serves stale data during network issues
- Manual retry buttons for user-initiated recovery

## Performance Considerations

### Optimization Features
- **API caching**: 10-minute TTL reduces redundant requests
- **Debounced search**: 500ms delay prevents excessive API calls
- **Minimal DOM updates**: Virtual DOM-like update patterns
- **Lazy loading**: Weather icons loaded on demand
- **Compression ready**: Minification-friendly code structure

### Development vs Production
- Development tools (window.WeatherAppDev) only available on localhost
- Performance monitoring and error logging hooks available
- Service Worker registration placeholder for PWA features

## Extending the Application

### Adding New Features
1. **New weather parameters**: Update `CONFIG.WEATHER_PARAMS` and add formatting in `Utils.format`
2. **Additional APIs**: Extend `WeatherAPI` with new endpoints and data processing
3. **UI components**: Add to `UI` module following existing patterns
4. **New units**: Extend `Utils.units` with conversion functions

### Customization Points
- **Weather icons**: Modify `CONFIG.WEATHER_CODES` mappings
- **Styling**: CSS custom properties in `:root` for theming
- **API settings**: Cache duration, timeout values, forecast periods in `CONFIG.SETTINGS`
- **Geolocation**: Timeout and accuracy settings configurable

## Development Workflow

### File Modification Priority
1. **Configuration changes**: `config.js` (settings, constants, element IDs)
2. **Utility functions**: `utils.js` (formatting, conversions, helpers)
3. **API integration**: `api.js` (endpoints, data processing, caching)
4. **UI behavior**: `ui.js` (DOM updates, event handling, state management)  
5. **App lifecycle**: `app.js` (initialization, error handling, development tools)

### Testing Approach
- Use browser dev tools for debugging
- Development helpers available in console (`WeatherAppDev.*`)
- Test offline behavior by disabling network
- Verify geolocation handling in different browsers
- Check responsive behavior across device sizes

### Common Development Tasks
- **Add new weather metric**: Config → API processing → Formatting → UI display
- **Modify caching behavior**: Update `CONFIG.SETTINGS.CACHE_DURATION` and `WeatherAPI` cache logic
- **Change default location**: Update `CONFIG.SETTINGS.DEFAULT_CITY`
- **Add new search features**: Extend `WeatherAPI.searchCities()` and `UI` suggestion handling