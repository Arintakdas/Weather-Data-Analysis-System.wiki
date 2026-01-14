# Data Format

This project expects weather data in CSV format. The default expected fields are:

CSV header (example)
```
timestamp,station_id,temperature_c,humidity_percent,wind_speed_kph,aqi
```

Field descriptions
- timestamp: ISO 8601 timestamp (e.g., `2025-07-01T14:30:00Z`)
- station_id: Identifier for the weather station (string)
- temperature_c: Temperature in degrees Celsius (float)
- humidity_percent: Relative humidity (0-100) (float)
- wind_speed_kph: Wind speed in kilometers per hour (float)
- AQI: Air Quality Index

Notes
- Missing values: use empty fields or `NA`. The parser will skip or treat them as missing; behavior configurable via flags.
- Timezones: timestamps should be in UTC for consistent aggregation unless the program is configured otherwise.
- Additional columns: extra columns are ignored by default but can be accessed by custom scripts.

Example row
```
2025-07-01T14:30:00Z,STN001,29.5,65,12.4,0.0
```

If you have a different data schema, update the parser or provide a mapping file — see [Architecture](Architecture.md) for parser locations.