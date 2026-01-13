t-ui 6.7 introduced the weather feature. Updated for 6.16+ with SMHI integration.

## Enable / Disable
- Enable: `$ tuiweather -enable`
- Disable: `$ tuiweather -disable`

## Set Location
SMHI (Swedish Meteorological Institute) requires coordinates in lat,lon format:

```bash
$ tuiweather -location 59.33,18.06
```

The app will automatically reverse-geocode coordinates to display the city name (e.g., "Stockholm"). If geocoding fails, coordinates will be shown instead.

Find coordinates for any location:
- [Google Maps](https://www.google.com/maps) - Right-click any location, select coordinates
- [LatLong.net](https://www.latlong.net/)

## Manual Update
```bash
$ tuiweather -update
```

Forces an immediate weather refresh from SMHI.

## Automatic Updates
Control periodic weather updates:
- Enable: `$ tuiweather -auto true` (default)
- Disable: `$ tuiweather -auto false`

Configure update interval in `behavior.xml`:
```xml
<string name="weather_update_time">3600</string>  <!-- seconds -->
```

## Weather Data Source

### SMHI (Current Implementation)
- **Provider**: Swedish Meteorological and Hydrological Institute
- **API**: Free, no authentication required
- **Coverage**: Accurate for Sweden and surrounding regions
- **Endpoint**: `opendata-download-metfcst.smhi.se/api/category/pmp3g`
- **Format**: JSON with hourly forecasts
- **Data**: Temperature, weather symbols (1-27), wind, precipitation

### Why SMHI?
- No API key required
- Reliable government weather service
- High-quality forecasts
- Simple REST API

## Display Format

### Default Format
```
%name: %main %temp°C
```

Example output:
```
Stockholm: Overcast -0.8°C
```

### Format Variables
- `%name` - Location name (reverse-geocoded from coordinates)
- `%main` - Weather condition (Clear sky, Overcast, Light rain, etc.)
- `%temp` - Temperature in Celsius
- `%t` - Alternative temperature variable

### Customizing Format
Edit `behavior.xml`:
```xml
<string name="weather_format">%name: %main %temp°C</string>
```

### Color and Formatting
Color specific parts:
```
%name: %main, Temperature: #991100[%temp°C]
```

More info: [HTMLExtract Formatting](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/HTMLExtract#the-replace-group)

### Temperature Conversion
Convert to Fahrenheit:
```
Temp: %temp$(*1.8+32)°F
```

## Configuration Files

### Location (behavior.xml)
```xml
<string name="weather_location">59.33,18.06</string>
```

### Auto-update (behavior.xml)
```xml
<bool name="weather_auto_update">true</bool>
```

### Display Format (behavior.xml)
```xml
<string name="weather_format">%name: %main %temp°C</string>
```

### Update Interval (behavior.xml)
```xml
<string name="weather_update_time">3600</string>  <!-- seconds -->
```

## Troubleshooting

### No location displayed (shows ": Overcast -0.8°C")
The app needs coordinates to work. Set location:
```bash
$ tuiweather -location 59.33,18.06
```

### Coordinates shown instead of city name
This happens when:
1. Geocoder service is unavailable on your device
2. No network connection for geocoding
3. Google Play Services not installed (required for Geocoder)

The weather will still work, just showing coordinates like "59.33, 18.06" instead of "Stockholm".

### Network error / Unable to resolve host
Check:
1. Internet connection is active
2. HTTPS traffic is allowed
3. No firewall blocking `opendata-download-metfcst.smhi.se`

### Couldn't get your location (GPS)
If not using `-location` parameter, the app tries to use GPS. Either:
1. Enable location services
2. Use manual coordinates: `$ tuiweather -location <lat>,<lon>`

## SMHI Weather Symbols

SMHI uses numeric codes (1-27) which are automatically converted:

| Code | Condition |
|------|-----------|
| 1 | Clear sky |
| 2 | Nearly clear sky |
| 3 | Variable cloudiness |
| 4 | Halfclear sky |
| 5 | Cloudy sky |
| 6 | Overcast |
| 7 | Fog |
| 8 | Light rain showers |
| 9 | Moderate rain showers |
| 10 | Heavy rain showers |
| 11 | Thunderstorm |
| 12 | Light sleet showers |
| 13 | Moderate sleet showers |
| 14 | Heavy sleet showers |
| 15 | Light snow showers |
| 16 | Moderate snow showers |
| 17 | Heavy snow showers |
| 18 | Light rain |
| 19 | Moderate rain |
| 20 | Heavy rain |
| 21 | Thunder |
| 22 | Light sleet |
| 23 | Moderate sleet |
| 24 | Heavy sleet |
| 25 | Light snowfall |
| 26 | Moderate snowfall |
| 27 | Heavy snowfall |

## Migration from OpenWeatherMap

If upgrading from a version that used OpenWeatherMap:

1. The `weather_key` setting is now deprecated (SMHI doesn't require keys)
2. Update location to coordinates format: `$ tuiweather -location <lat>,<lon>`
3. Default format was updated to `%name: %main %temp°C`
4. Old formats may auto-migrate on first run

## Additional Resources

- [SMHI Open Data Portal](https://opendata.smhi.se/)
- [SMHI API Documentation](https://opendata.smhi.se/apidocs/metfcst/)
- [Weather Data Tutorial](https://opendata.smhi.se/apidocs/) - Access via `$ tuiweather -tutorial`
