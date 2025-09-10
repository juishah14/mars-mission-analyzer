# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

The Mars Mission Analyzer is a data analysis project focused on space mission data from 2030-2070. The primary dataset contains detailed records of space missions to various destinations including Mars, Jupiter, Saturn, Venus, and exoplanets like Kepler-186f and TRAPPIST-1e.

## Data Structure

### Primary Data File
- **`space_missions.log`**: A large structured log file (~104,000 lines) containing space mission records
- **Format**: Pipe-delimited with fields: Date | Mission ID | Destination | Status | Crew Size | Duration (days) | Success Rate | Security Code
- **Data Range**: Space missions from 2030 to 2070
- **Encoding**: UTF-8, version 3.7.2
- **Contains**: Mission status (In Progress, Completed, Failed, Aborted, Planned, Partial Success), crew information, success rates, and security codes

### Data Analysis Commands

Since this is a data analysis project, common operations would involve:

**View recent missions:**
```powershell
Get-Content space_missions.log -Tail 20
```

**Count total missions:**
```powershell
Get-Content space_missions.log | Measure-Object -Line
```

**Filter by destination (e.g., Mars missions):**
```powershell
Select-String -Path space_missions.log -Pattern "\|Mars\|" | Select-Object -First 10
```

**Filter by status (e.g., completed missions):**
```powershell
Select-String -Path space_missions.log -Pattern "\|Completed\|" | Select-Object -First 10
```

**Find missions by year range:**
```powershell
Select-String -Path space_missions.log -Pattern "^204[0-9]" | Select-Object -First 10
```

**Extract mission statistics:**
```powershell
# Count missions by status
(Select-String -Path space_missions.log -Pattern "\|Completed\|").Count
(Select-String -Path space_missions.log -Pattern "\|Failed\|").Count
(Select-String -Path space_missions.log -Pattern "\|In Progress\|").Count
```

### Data Integrity Features
- **Checkpoints**: Regular checkpoint markers throughout the log (e.g., "CHECKPOINT: Record batch 213")
- **Internal Reviews**: Flagged sectors requiring review (e.g., "Internal review required for mission sector 5464")
- **Data Validation**: Checksum verification (3f8a9b2c7d6e5f4a1b2c3d4e5f6a7b8c9d0e1f2a)

## Key Analysis Areas

When working with this dataset, focus on:

1. **Mission Success Analysis**: Correlating success rates with destinations, crew sizes, and mission durations
2. **Temporal Trends**: Mission frequency and success rates over the 2030-2070 timeframe
3. **Resource Allocation**: Crew size optimization and mission duration patterns
4. **Destination Analysis**: Success rates and mission characteristics by planetary destination
5. **Risk Assessment**: Failed and aborted mission patterns

## Data Quality Considerations

- Large file size requires efficient processing techniques
- Pipe-delimited format with occasional formatting inconsistencies
- Security codes present - handle sensitive information appropriately
- Mixed mission statuses require careful filtering
- Some records may contain irregular spacing or formatting

## Development Environment

This project appears to be primarily data-focused rather than code-focused. When developing analysis tools:

- Use streaming approaches for the large log file
- Consider PowerShell for Windows-based analysis or cross-platform tools
- Implement proper error handling for malformed log entries
- Consider data validation against the checksum when modifying the file
