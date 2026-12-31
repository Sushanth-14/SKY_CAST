# ☀️ SkyCast

A weather app that shows you what it's like outside right now and gives you a peek at the next five days.

Type in a city, or let the app use your location. The weather comes from [OpenWeatherMap](https://openweathermap.org/), and the background changes colour to suit the conditions. It's laid out mainly with desktop screens in mind.

## What you can do with it

- Search for any city
- Use your current location instead of typing
- See the temperature, what it feels like, humidity, wind speed and a short description with a matching icon
- Look ahead five days in a neat row of small cards

Temperatures are in °C and wind speed is in metres per second.

There's a spinner while the data is on its way, and the main weather card eases into view when it arrives.

## Built with

- **React** and **TypeScript** for the app itself
- **Vite** to run and build it
- **Tailwind CSS** for styling, with **shadcn/ui** for the input and button
- **Framer Motion** for the animation
- **Lucide** for the icons
- **date-fns** to work out the day names

## Running it

You'll need [Node.js](https://nodejs.org/) (version 18 or newer) and a free API key from OpenWeatherMap.

**1. Get the code**

```bash
git clone https://github.com/Sushanth-14/SKY_CAST.git
cd SKY_CAST
```

**2. Install the dependencies**

```bash
npm install
```

**3. Add your API key**

Create a file called `.env` in the project folder and put this in it:

```bash
VITE_WEATHER_API_KEY=your_openweather_api_key_here
```

**4. Start it**

```bash
npm run dev
```

Vite will print a local address in the terminal. Open that in your browser.

### If every city says "City not found"

Check your API key first. The app shows that same message whenever a search request fails, including when the key is wrong. A brand new key can also take a little while to start working.

## Other commands

| Command | What it does |
|---|---|
| `npm run build` | Type-checks the code and builds it for production |
| `npm run preview` | Lets you try the production build on your own machine |
| `npm run lint` | Checks the code with ESLint (it currently reports a few errors, mostly from using `any`) |

## How it works

When you search, the app asks OpenWeatherMap for two things at the same time: the current weather and the forecast.

The forecast arrives in three-hour steps. To keep things simple, the app picks the 12:00 UTC entry for each day. That's UTC, not your local noon, so in India, for example, you're seeing the weather at 5:30 in the evening.

The background depends on the main condition. Clear, cloudy, rain, thunderstorm, snow, mist and fog each get their own gradient, and anything else falls back to light blue.

## Where to look in the code

| File | What's inside |
|---|---|
| `src/App.tsx` | Search, location, fetching the data and picking the background |
| `src/components/WeatherCard.tsx` | The current weather card |
| `src/components/ForecastRow.tsx` | The five-day row |
| `src/components/ui/` | The input and button |

## A note on your API key

`.env` is listed in `.gitignore`, so your key won't get committed by accident. It isn't truly secret, though. Vite puts any variable starting with `VITE_` into the code sent to the browser, so anyone visiting a deployed copy of the app could find it. That's usually fine for a personal project on a free key. For anything bigger, send the requests through a small server of your own.

## Things that could be better

- Show each day's real high and low. The two numbers on a forecast card currently come from a single three-hour slot
- Pick forecast times based on the city's own time zone
- Give clearer error messages, so a bad key doesn't look like a missing city
- Encode city names before putting them in the request address
- Make the text easier to read on the dark rain and thunderstorm backgrounds
- Make the layout adapt to small screens
