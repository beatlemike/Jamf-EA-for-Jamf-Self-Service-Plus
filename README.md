<img src="Jamf%20EA%20Scripts%20Icon.png" alt="Jamf EA Scripts" width="128">

# Last 5 Reasons for Jamf Self Service Plus
![platform][platform-Jamf-shield] ![language][language-zshell-shield]

**macOS** extension attribute for use in **Jamf** that reports the last 5 reasons users gave when elevating to admin through **Jamf Connect** in **Jamf Self Service Plus**.

---

## Script Overview

| Script | Reads Unified Log | Reads Jamf Connect Log | Saves Reasons Locally | Tab-Separated Output |
|--------|-------------------|------------------------|-----------------------|----------------------|
| Last 5 Reasons for Jamf Self Service Plus | ❌ | ✅ | ❌ | ✅ |

---

## Table of Contents

- [What It Does](#what-it-does)
- [Where It Looks](#where-it-looks)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Notes for Developers](#notes-for-developers)

---

## What It Does

- Reads Jamf Connect's user elevation reasons log
- Parses each reason into a tab-separated date/time, user, and reason
- Returns the last 5 reasons to Jamf Pro

---

## Where It Looks

**Jamf Connect elevation reasons log:**
```
/Library/Logs/JamfConnect/UserElevationReasons.log
```

---

## How It Works

1. **Read Elevation Log**
   - Reads the Jamf Connect elevation reasons log
   - Returns an empty result if the log doesn't exist

2. **Parse Reasons**
   - Strips the timezone offset and message text via `sed`
   - Reformats each entry into a tab-separated line:
     ```
     2026-12-03 10:15:22	jdoe	Installing printer driver
     ```
   - Filters out blank lines

3. **Exit**
   - Returns the last 5 reasons as the extension attribute result
   - Output format matches the Last 5 Reasons for SAP Privileges extension attribute

---

## Usage

Intended to be deployed as a Jamf Pro extension attribute:

- **Data Type:** String
- **Input Type:** Script
- Runs as `root` during inventory update, no Jamf script parameters required
- Results appear after each Mac computer's next inventory update
- Requires Jamf Connect with privilege elevation enabled

---

## Notes for Developers

- Jamf Connect writes reasons to its own log file, not the unified log, so macOS log cleanup doesn't remove them
- No local copy of reasons is saved since the Jamf Connect log already persists
- No Jamf script parameters are used

[platform-Jamf-shield]: https://img.shields.io/badge/platform-Jamf-blue  
[language-zshell-shield]: https://img.shields.io/badge/language-zshell-green