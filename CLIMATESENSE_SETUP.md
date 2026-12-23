# ClimateSense Weather Intelligence

This workspace did not contain the original Streamlit ClimateSense app files, so the requested advanced weather features were added as a self-contained Streamlit extension under `src/`.

## What was added

- Real-time interactive radar map using RainViewer tiles when available
- Street-level map click rain inspection
- AI-style rain nowcasting for 7, 15, and 30 minutes
- Weather alert subscription, popup-style alert feed, history, unread count, and clear action
- Global city search with saved locations, favorites, and recent searches
- AI weather insights based on forecast and nowcast outputs
- Hourly and daily forecast cards/charts
- Animated radar playback controls with timeline and speed selector
- Storm monitoring with markers, paths, speed, direction, and risk
- AQI summary and detailed weather conditions
- CSV forecast export and text report export
- Light/dark dashboard controls
- API failure fallback to deterministic demo data

## Install

```powershell
pip install -r requirements.txt
```

## Run

```powershell
streamlit run src/app.py
```

You can also run the IDE-opened entry point:

```powershell
streamlit run src/evaluate.py
```

## Optional API keys

The app works without keys by using Open-Meteo and RainViewer where available, then falling back to demo data if requests fail.

For OpenWeatherMap tile layers, add this to `.streamlit/secrets.toml`:

```toml
OPENWEATHER_API_KEY = "your-key"
```

## Notes

- Existing Flask/EduAI files were not changed.
- Existing rainfall prediction/model training files, if added later, can import `src/weather_intelligence.py` and replace the fallback nowcast with LSTM outputs.
- Weather API responses are cached for fast map and card refreshes.
