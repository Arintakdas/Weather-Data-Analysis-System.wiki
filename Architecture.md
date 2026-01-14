# Architecture

High-level architecture and implementation notes.

Project layout (example)
```
/src
  main.c            # entry point and CLI
  parser.c          # CSV parsing and validation
  analysis.c        # statistics and trend detection
  output.c          # report generation and formatting
  utils.c           # helper functions
/include
  parser.h
  analysis.h
  utils.h
/data
  sample_weather.csv
/scripts
  run_all.sh
README.md
Makefile
```
```
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        15-01-2026  01:03 AM                .git
d-----        13-01-2026  01:59 PM                .vscode
d-----        13-01-2026  11:50 PM                backend
d-----        13-01-2026  01:59 PM                frontend_web
-a----        07-01-2026  06:09 PM           3043 fix_data.py
-a----        15-01-2026  12:03 AM           2976 README.md
-a----        07-01-2026  05:35 PM           1780 Walkthrough.md
-a----        15-01-2026  12:03 AM           1151 weather.h
```> 

Components
- main.c
  - Parses CLI arguments, orchestrates data flow.
- parser.c
  - Robust CSV reader: handles headers, missing values, basic type conversion.
  - Extensible mapping for custom columns.
- analysis.c
  - Implements aggregations and statistics.
  - Contains simple trend and alert logic.
- output.c
  - Formats results into text reports (and optionally JSON).
- utils.c
  - Common utilities: timestamp parsing, numeric helpers.

Extending the system
- To add a new statistic:
  1. Implement function in analysis.c and declare in analysis.h.
  2. Expose the option in CLI parsing in main.c.
  3. Update tests and documentation.
- To support new input formats (e.g., JSON):
  - Add a new parser module (parser_json.c) and register input format selection in CLI.

Testing
- Unit tests (if present) are in `tests/`.
- For manual testing, sample datasets are in `data/`.

Where to look for implementation details
- Parser: src/parser.c and include/parser.h
- Analysis algorithms: src/analysis.c
- CLI options and main flow: src/main.c