# Weather Report in C

A console C application that analyzes daily temperature readings over a user-specified reporting period.

## Features
- Validates user input period (`1` to `60` days)
- Computes average temperature in Celsius (`averageTemperature`)
- Identifies highest and lowest temperatures along with their day numbers (`Max_Min_Temperature`)
- Prints a formatted daily table converting Celsius to Fahrenheit (`DisplayTemperatureFromArray`)

## Compile and Run
```bash
gcc weather.c -o weather
./weather
```

## Sample Output
```text
Enter Your Period Like:(a month, two months, 3 months): 5
The Temperature readings of 5 Days View Here:
Average Temperature: 26.52 C
Highest Temperature: 28.30 C (Day 1)
Lowest Temperature: 24.10 C (Day 5)
```

## Project Files
- `weather.c` — Core C source file
- `C___progrmming__final__Assignment__.txt` — Assignment notes and step outline
- `.vscode/tasks.json` & `.vscode/settings.json` — Editor C build configuration

## Notes
Compiled executables (`*.exe`, `*.o`, `*.out`) are ignored via `.gitignore` so only source files are tracked.
