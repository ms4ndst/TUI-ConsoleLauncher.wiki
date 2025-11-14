t-ui 6.7 introduced the new weather feature.

######## **Actually this is in BETA** ########

## Enable

`$ tuiweather -enable`

## Disable

`$ tuiweather -disable`

# Troubleshooting

## The weather API is busy. Trying again at...

This happens because t-ui uses a **free** API to gather info about the weather in your area (I can't afford a paid service). But there's a limit, **60** requests **per minute**. So, if the maximum amount of requests have already been reached, you'll have to wait **a minute**, and so on, until you find a free slot.

### How can I avoid this?

1. Open [this](https://home.openweathermap.org/users/sign_up) link
2. Sign up. You can use **any** email, any password, any username, you **won't** need them **anymore**
3. Open the page "**API keys**" (or click on [this](https://home.openweathermap.org/api_keys) link)
4. Copy the **first** key, the **alphanumeric** sequence below the **Key** header
5. Open t-ui, type `$ tuiweather -set_key ` and paste your key
6. Restart t-ui

## Couldn't get your location

This happens because t-ui wasn't able to get your coords (your GPS sensor may be off or unavailable).

### Fix

`config -set weather_location [cityID OR coords]`<br>

- `[coords]` -> latitude and longitude with a comma between (45.6,13.7)
- `[cityID]` -> your city ID, which you can find [here](http://bulk.openweathermap.org/sample/city.list.json.gz)

# Format

The current weather is stored with **JSON**. You can see an **example** [here](http://samples.openweathermap.org/data/2.5/weather?q=London,uk&appid=b6907d289e10d714a6e88b30761fae22).
<br><br>
You can **gather** the information that you want inside t-ui with this **format**:<br>
`%[name]`<br><br>
For instance, if you want to know **only** the *humidity* level, you will change your format to:<br>
`%humidity` or better `Humidity: %humidity%`<br><br>
The second example will appear like this:<br>
`Humidity: 56%`

### Repeated values

Since **some** `%name` (like *main*) appear **multiple times** inside the JSON file, you can **select** the one you want with **this** format:<br>
`%[name][n]`<br><br>
For instance, this format selects the third *main* inside the file:<br>
`%main3`

### Replace/Color

You can **replace** some portions of your weather to customize them.<br>
For instance, let's say you want to change the weather label "Rain" to "Tears from the sky". This is how you would do it:<br>
`#[Rain/Tears from the sky]%description`<br><br>
You can color a piece of text with this format:<br>
`Weather: %main, Temperature: #991100[%temp]`<br><br>
More info [here](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/HTMLExtract#the-replace-group).

### Conversion

You can switch between Celsius and Fahrenheit using this special sequence:<br>
`Temp: %temp$(*1.8+32)`