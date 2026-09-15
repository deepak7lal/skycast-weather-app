# SkyCast — Weather App

Search any city and see its current conditions: temperature, humidity, wind
speed, and a matching weather icon. Data comes from the
[OpenWeatherMap](https://openweathermap.org/api) current weather API.

## How it is built

Plain HTML, CSS and JavaScript — `fetch` against OpenWeatherMap, no framework
and no build step.

| File | Purpose |
|---|---|
| `jok.html` | The app |
| `sty.css` | Styles |
| `index.html.txt` | An earlier copy; see below |

## Running it

```bash
git clone https://github.com/deepak7lal/skycast-weather-app.git
cd skycast-weather-app
python -m http.server 8000
```

Then visit http://localhost:8000/jok.html.

## Configuration

The OpenWeatherMap key is currently hard-coded in `jok.html`. That is fine for a
local demo and wrong for anything published: the key is visible to anyone who
opens the page or reads this repository, and it is billed to the account that
issued it.

For a deployed version, put the key behind a small proxy that adds it
server-side, and rotate the one in the source.

## Known issues

- `index.html.txt` cannot be served as a page because of the `.txt` extension.
  `jok.html` is the working copy; the two files should be reconciled and the
  entry point renamed to `index.html`.
