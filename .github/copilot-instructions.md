# Weather Station Uploader blueprint

A Home Assistant automation blueprint that uploads weather sensor data to Időkép, Metnet, MET-ÉSZ and Weather Underground.

**This blueprint is being replaced by the Weather Station Uploader integration (adkulik/ha-weather-station-uploader).** It still works and gets fixes, but new features and new networks go into the integration. A request for a new feature should be pointed there.

## Layout

- `weather-uploader.yaml`: the current blueprint (3.x). It needs a `rest_command.weather_upload` entry in the user's `configuration.yaml`.
- `idokep.hu-uploader.yaml`: the older, Időkép-only blueprint (2.x). Kept so existing users are not broken; fixes only.
- `README.md` (English) and `README.hu.md` (Hungarian): the same content in two languages.

## Rules for changes

- The blueprint's own texts (input names and descriptions) are in Hungarian, because most users upload to the Hungarian networks. Keep them Hungarian; the README lists every field with its English meaning.
- Do not rename or remove an input: that breaks every automation made from the blueprint. Add new inputs with a default that keeps the old behaviour.
- An unavailable or unknown sensor is left out of the upload. Never send a zero or an old value in its place.
- Each network gets its own units and number format (°C/°F, hPa/inHg, m/s/mph, mm/inch, decimal comma or point). A change must state the unit of every field it touches.
- Templates must work on the minimum Home Assistant version the README names (2024.10).
- Passwords and station keys are inputs; they must not be written to the log or the logbook.
- Keep `README.md` and `README.hu.md` in step in the same pull request.

## When you review a pull request

- Look for real defects first: Jinja templates that fail on `unavailable`, wrong unit conversions, a changed input that breaks existing automations.
- Check unit conversions by hand and say which value you checked.
- Say what breaks and for whom. Skip style remarks.
