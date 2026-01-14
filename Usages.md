# Usage

This page shows how to run the program and interprets outputs.

Basic usage
```bash
# Basic invocation
./weather_main -i data/sample_weather.csv -o output/report.txt

# Example with options:
./weather_main --input data/sample_weather.csv --output output/report.txt --min-temp -20
```

Common command-line options
- `-i`, `--input` : Path to input CSV file.
- `-o`, `--output`: Path to output (text report).
- `-s`, `--stats` : Comma-separated list of statistics to compute (mean,min,max,std).
- `-t`, `--threshold` : Thresholds for alerts, format `temp:40,wind:60`.
- `-h`, `--help` : Show help text.

Example
```bash
./weather_main -i data/2025-07-sensor.csv -o output/july_report.txt -s mean,max,min,std
```
This produces `output/july_report.txt` containing computed statistics for each parameter.

Output explanation
- The report contains:
  - Header with dataset and processing timestamp.
  - Per-parameter summary: count, mean, min, max, std.
  - Alerts for any threshold exceedances.
  - Optional: trend summary (increasing/decreasing) if enabled.

Batch mode (using provided batch script)
- On Windows, run `run_all.bat` to process all `data/*.csv`.
- On UNIX-like systems, a `scripts/run_all.sh` may be provided; run:
```bash
bash scripts/run_all.sh
```

Logging and verbosity
- Use `-v` for verbose logs (if supported).
- Check `logs/` directory (if created) for runtime logs.

Sample datasets
- See `data/sample_weather.csv` for a minimal example (header + rows). See [Data Format](Data-Format.md) for field descriptions.