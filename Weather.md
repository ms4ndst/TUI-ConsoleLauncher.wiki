t-ui 6.7 introduced the weather feature.

## Enable / Disable
- Enable: `$ tuiweather -enable`
- Disable: `$ tuiweather -disable`

## Manual update
`$ tuiweather -update`

Notes:
- This works only if weather is enabled **and** you configured a custom OpenWeatherMap key via `tuiweather -set_key`.

## Troubleshooting

### The weather API is busy. Trying again at...
This happens because t-ui uses a **free** API to gather info about the weather in your area. There is a limit of **60** requests **per minute**.

#### How can I avoid this?
1. Open [OpenWeatherMap sign up](https://home.openweathermap.org/users/sign_up)
2. Create an account
3. Open the "API keys" page: https://home.openweathermap.org/api_keys
4. Copy your key
5. In t-ui, run: `$ tuiweather -set_key <yourKey>`
6. Restart t-ui

### Couldn't get your location
This happens because t-ui wasn't able to get your coords (GPS sensor may be off or unavailable).

Fix:
`config -set weather_location [cityID OR coords]`

- `[coords]` -> latitude and longitude with a comma between (45.6,13.7)
- `[cityID]` -> your city ID, which you can find here: http://bulk.openweathermap.org/sample/city.list.json.gz

## Format
The current weather is stored as **JSON**. Example response:
http://samples.openweathermap.org/data/2.5/weather?q=London,uk&appid=b6907d289e10d714a6e88b30761fae22

### Default format (v6.18 ms4ndst fork)
Recent versions default to:
`%name: %main %temp°C`

If you previously used an older default like `Weather: ...` / `Temp: ...`, the app may auto-migrate you to the new default.
If you want to keep a custom format, make sure it includes `%name`.

### Placeholders
You can gather the information you want with this format:
`%[name]`

Example (humidity):
`Humidity: %humidity%`

### Repeated values
Some fields (like `main`) can appear multiple times. Select the nth value with:
`%[name][n]`

Example:
`%main3`

### Replace/Color
You can replace parts of the output:
`#[Rain/Tears from the sky]%description`

You can color a piece of text:
`%name: %main, Temperature: #991100[%temp]`

More info: https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/HTMLExtract#the-replace-group

### Conversion
Switch between Celsius and Fahrenheit using:
`Temp: %temp$(*1.8+32)`
