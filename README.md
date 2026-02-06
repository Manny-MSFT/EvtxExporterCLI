# EvtxExporterCLI

A command-line tool to export Windows Event Log files (.evtx) to CSV, TXT, or JSON format with support for provider databases to resolve event descriptions when local providers are unavailable.

## Features

- ✅ Export EVTX files to **CSV**, **TXT**, or **JSON**
- ✅ **Wildcard support** for input files (`*.evtx`)
- ✅ **Provider database support** for offline description resolution
- ✅ **Filter events** by level, source, event ID, or time range
- ✅ **Per-file output** or combined output
- ✅ **Self-contained executable** - no .NET installation required

## Installation

### Option 1: Build from source
```bash
cd EvtxExporterCLI
dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true
```

The executable will be at:
```
bin\Release\net8.0-windows\win-x64\publish\EvtxExporterCLI.exe
```

### Option 2: Use pre-built release
Copy `EvtxExporterCLI.exe` to any location.

## Usage

### Basic Examples

```bash
# Export single file to CSV (auto-named output)
EvtxExporterCLI -i "C:\Logs\Security.evtx"

# Export all EVTX files in a folder (creates one CSV per file)
EvtxExporterCLI -i "C:\Logs\*.evtx"

# Export with provider databases for better descriptions
EvtxExporterCLI -i "C:\Logs\*.evtx" -d "C:\ProvidersDB\*.db"

# Export to JSON format
EvtxExporterCLI -i "C:\Logs\*.evtx" -f json

# Combine all files into single output
EvtxExporterCLI -i "C:\Logs\*.evtx" -o "C:\Output\combined.csv"
```

### Filtering Examples

```bash
# Filter by level (Error and Warning only)
EvtxExporterCLI -i "*.evtx" -l Error -l Warning

# Filter by source/provider name
EvtxExporterCLI -i "*.evtx" -s "Microsoft-Windows-Security*"

# Filter by event ID
EvtxExporterCLI -i "*.evtx" --id 4624 --id 4625

# Filter by time range
EvtxExporterCLI -i "*.evtx" --start-time "2026-01-01" --end-time "2026-02-01"

# Combine filters
EvtxExporterCLI -i "*.evtx" -l Error -l Critical --start-time "2026-01-01" -f json
```

## Command Reference

| Option | Short | Description |
|--------|-------|-------------|
| `--input` | `-i` | Input EVTX file(s). Supports wildcards (`*.evtx`) |
| `--output` | `-o` | Output file path. If omitted, creates per-file output |
| `--format` | `-f` | Output format: `csv`, `txt`, or `json` (default: csv) |
| `--database` | `-d` | Provider database file(s). Supports wildcards (`*.db`) |
| `--level` | `-l` | Filter by level: Critical, Error, Warning, Information, Verbose |
| `--source` | `-s` | Filter by source/provider name (supports `*` wildcard) |
| `--id` | | Filter by event ID(s) |
| `--start-time` | | Include events on or after this time |
| `--end-time` | | Include events on or before this time |
| `--sort` | | Sort order by time: `asc` or `desc` (default: desc) |
| `--no-header` | | Suppress header row in CSV/TXT output |
| `--quiet` | `-q` | Suppress progress messages |
| `--help` | `-h` | Show help |

## Provider Databases

Provider databases contain event message templates for resolving descriptions when analyzing logs from another machine. Use databases from [EventLogExpert](https://github.com/microsoft/EventLogExpert).

Available databases:
- `Windows 2022.db`, `Windows 2019.db`, `Windows 2016.db`, `Windows 2012R2.db`
- `Exchange 2019.db`, `Exchange 2016.db`
- `SQL 2017.db`

```bash
# Load all databases from a folder
EvtxExporterCLI -i "*.evtx" -d "C:\ProvidersDB\*.db"

# Load specific databases
EvtxExporterCLI -i "*.evtx" -d "Windows 2022.db" -d "Exchange 2019.db"
```

## Output Behavior

| Input | Output Flag | Result |
|-------|-------------|--------|
| Single file | None | `FileName.csv` (same folder as input) |
| Wildcard `*.evtx` | None | One `.csv` per input file |
| Any | `-o combined.csv` | Single combined file |

## Output Format Examples

### CSV
```csv
TimeCreated,Level,Source,EventID,Description,SourceFile
2026-02-05 02:43:32,Information,Microsoft-Windows-SMBServer,1905,"The server closed...",ServerA\SMBServer-Operational.evtx
```

### JSON
```json
[
  {
    "timeCreated": "2026-02-05T02:43:32",
    "level": "Information",
    "source": "Microsoft-Windows-SMBServer",
    "id": 1905,
    "description": "The server closed...",
    "sourceFile": "ServerA\\SMBServer-Operational.evtx"
  }
]
```

---

## Flag Combination Examples

### Security Forensics
```bash
# Find failed logon attempts (4625) from all Security logs
EvtxExporterCLI -i "C:\Logs\*Security*.evtx" -d "*.db" --id 4625 -f json -o failed_logons.json

# Audit account lockouts (4740) in a time window
EvtxExporterCLI -i "*.evtx" -s "Microsoft-Windows-Security*" --id 4740 --start-time "2026-02-01" --end-time "2026-02-05"

# All authentication events sorted oldest first
EvtxExporterCLI -i "Security.evtx" -d "Windows 2022.db" --id 4624 --id 4625 --id 4648 --sort asc
```

### Error Investigation
```bash
# All errors and criticals from Application log as JSON
EvtxExporterCLI -i "Application.evtx" -d "*.db" -l Error -l Critical -f json

# Errors from specific source in time range
EvtxExporterCLI -i "*.evtx" -l Error -s "MSSQLSERVER" --start-time "2026-02-04" -d "SQL 2017.db"

# Combine multiple servers' System logs into one report
EvtxExporterCLI -i "C:\Logs\Server*\System.evtx" -l Error -l Warning -o combined_errors.csv
```

### Daily Operations
```bash
# Quick export of today's warnings (quiet mode, no header for scripts)
EvtxExporterCLI -i "System.evtx" -l Warning --start-time "2026-02-05" -q --no-header

# Export all levels to TXT for reading
EvtxExporterCLI -i "Application.evtx" -d "*.db" -f txt -o readable_report.txt

# Multiple databases for mixed server environment
EvtxExporterCLI -i "*.evtx" -d "Windows 2022.db" -d "Exchange 2019.db" -d "SQL 2017.db"
```

### Wildcard Patterns
```bash
# All EVTX files in subfolders (per-file output)
EvtxExporterCLI -i "C:\Logs\**\*.evtx" -d "C:\DB\*.db"

# Specific log types across servers
EvtxExporterCLI -i "C:\Logs\*\*Security*.evtx" -l Error -f json

# Load all provider databases from folder
EvtxExporterCLI -i "System.evtx" -d "C:\ProviderDB\*.db"
```

### Scripting & Automation
```bash
# Quiet mode for scripts (no progress output)
EvtxExporterCLI -i "*.evtx" -d "*.db" -q -o output.csv

# No header for appending to existing CSV
EvtxExporterCLI -i "new_logs.evtx" --no-header -q >> existing.csv

# JSON for programmatic parsing
EvtxExporterCLI -i "*.evtx" -d "*.db" -l Error -f json -o errors.json
```

### Complete Examples
```bash
# Full forensic export: all filters, provider DBs, JSON, combined output
EvtxExporterCLI -i "C:\Evidence\*.evtx" -d "C:\DB\*.db" -l Error -l Critical -s "Microsoft-Windows-Security*" --id 4625 --id 4648 --start-time "2026-01-01" --end-time "2026-02-01" --sort asc -f json -o forensic_report.json

# Minimal: single file, auto-named output, defaults
EvtxExporterCLI -i "System.evtx"

# Per-file export with databases and filtering
EvtxExporterCLI -i "C:\Servers\*.evtx" -d "*.db" -l Error -l Warning --start-time "2026-02-01"
```

---

## Build Options

```bash
# Self-contained (73MB, no dependencies)
dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true

# Framework-dependent (smaller, requires .NET 8)
dotnet publish -c Release -r win-x64 --no-self-contained -p:PublishSingleFile=true

# Trimmed (smallest ~35MB, may have compatibility issues)
dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:PublishTrimmed=true

# ARM64 Windows
dotnet publish -c Release -r win-arm64 --self-contained -p:PublishSingleFile=true
```

## License

MIT License

---

## Acknowledgments & Attributions

### EventLogExpert

This project uses the **provider database format** from [EventLogExpert](https://github.com/microsoft/EventLogExpert), a Windows Event Log viewer by Microsoft.

The provider database reading code (Entity Framework Core models, compressed JSON converters, and database schema) is derived from EventLogExpert's `EventLogExpert.Eventing` library.

```
MIT License

Copyright (c) Microsoft Corporation.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE
```

**EventLogExpert Key Features:**
- Quickly load huge .evtx files with multi-file support
- View multiple .evtx files in an interleaved combined view
- See event description previews right in the table
- Filter using friendly drop-downs or LINQ expressions
- Create event databases to view logs on machines without the product installed

For the full GUI experience, download EventLogExpert from:
https://github.com/microsoft/EventLogExpert/releases/latest/
