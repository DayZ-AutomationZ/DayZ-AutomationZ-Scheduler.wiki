[![dashboard.png](https://i.postimg.cc/cJpPPjBL/dashboard.png)](https://postimg.cc/LqVy1xWc)
# Dashboard

The Dashboard is your control center.

## What you can do here
- **Start / Stop** the scheduler (turn automation on/off)
- **Run Selected Task Now** (manual trigger for testing)
- **Test Connection** for the currently selected profile
- Watch the **live log** output at the bottom

## Scheduler status
At the top, you will see:
- `Scheduler: STOPPED` or `Scheduler: RUNNING`

If you want true automation, keep the scheduler running (or enable auto-start in Settings).

## When to use "Run Selected Task Now"
Use it to validate:
- FTP credentials are correct
- preset files exist
- mapping paths are correct
- overwrites happen where you expect

[![tasks.png](https://i.postimg.cc/gJ0Gk1ZY/tasks.png)](https://postimg.cc/t18KBSkf)
# Tasks

Tasks are the **automation layer**. A task is a scheduled job that uploads a preset to a server.

## Task list (left side)
Each task shows:
- Enabled/Disabled status
- Task name
- Day + time
- Profile name
- Preset name

## Task details (right side)

### Name + Enabled
- Name is just for you (e.g. "Raid ON", "Loadout Monday")
- If **Enabled** is unchecked, the task will never run

### Profile
Select the server connection to use (from Profiles).

### Preset
Select which preset folder to upload from (inside your presets directory).

### Days + Time
- Choose one or more days (Mon-Sun)
- Set **Hour** (0-23) and **Minute** (0-59)
No dates required. This is meant for repeating weekly automation.

### Dry run
If enabled:
- the task will log what it *would* do
- **no upload** is performed

### Which mappings this task uses
You can choose:

**1) Use globally enabled mappings**
- Runs every mapping that is currently enabled in the Mappings tab

**2) Use selected mappings**
- Lets you pick only the mappings you want this task to run
- This is ideal for tasks like "Raid ON" or "Loadout Monday" where you only want a subset

## Good patterns

### Weekend raids
- Task: Raid ON (Fri 18:00) using only "Raids ON" mapping
- Task: Raid OFF (Sun 23:59) using only "Raids OFF" mapping

### Daily loadouts
- One task per weekday, each using a different preset and mapping subset

[![profiles.png](https://i.postimg.cc/rsrC0V0L/profiles.png)](https://postimg.cc/7JqTjynB)
# Profiles

Profiles store your FTP/FTPS server connection details.

## Why profiles exist
Most admins manage more than one server:
- Live server + test server
- Multiple DayZ servers
- Website hosting + game server

Profiles let you store each connection once and reuse it across tasks.

## Fields explained
- **Name**: label shown in dropdowns (e.g. "The Long Hunt")
- **Host**: FTP hostname (e.g. `ftp.yourhost.com`)
- **Port**: usually 21 (or provider-specific)
- **Username / Password**: FTP credentials
- **Use FTPS**: enable if your provider requires FTP over TLS
- **Remote root**: the folder that tasks consider as the base path

### Example remote roots
- Nitrado DayZ: `/dayzstandalone`
- Common web hosting: `/public_html`
- Custom server: `/var/www/site` (provider dependent)

## Tips
- Root paths and filenames are often case-sensitive on Linux servers.
- If overwriting does not happen, check the remote filename carefully.

[![mappings.png](https://i.postimg.cc/jSsPKQhQ/mappings.png)](https://postimg.cc/w7G7QNZ7)
# Mappings

Mappings are the **safety and precision** layer.

A mapping defines exactly:
`presets/<PresetName>/<LocalFile>` -> `<RemoteRoot>/<RemotePath>`

## Fields explained
- **Name**: a friendly label (e.g. "Raids ON")
- **Enabled**: if off, this mapping is ignored
- **Local file**: filename inside the preset folder
- **Remote path**: destination path relative to the profile root
- **Backup before overwrite**: downloads the current remote file before upload

## Important overwrite rule
FTP overwrites only when the **remote filename is exactly the same**.

Small mistakes create new files instead of overwriting:
- BBP vs BPP (typo)
- wrong case (Linux is often case-sensitive)
- extra spaces

## Good mapping examples
- `BBP_raid_on.json` -> `config/BaseBuildingPlus/BBP_Settings.json`
- `messages.xml` -> `mpmissions/dayzOffline.chernarusplus/db/messages.xml`

## Using mappings with tasks
Tasks can run:
- all globally enabled mappings, OR
- only selected mappings (recommended for precise automation)

[![settings.png](https://i.postimg.cc/SNVjL0Ww/settings.png)](https://postimg.cc/1fn9Pj7H)
# Settings

Settings control the scheduler behavior and file locations.

## FTP timeout (seconds)
How long the app waits before a connection/upload is considered failed.

If you have a slow host, you can increase this value.

## Scheduler tick (seconds)
How often the scheduler checks if tasks should run.

Example: 20 seconds means it checks three times per minute.

## Presets folder
Where your preset folders live.

You can point this to any location on your PC.
This is useful if you want to share presets between tools or keep them in a central folder.

## Auto-start scheduler on launch
If enabled, the scheduler starts automatically when you open the app.
This is recommended if you run AutomationZ on a dedicated always-on machine.

---
🧩 Part of AutomationZ Control Center
This tool is part of the AutomationZ Admin Toolkit:

- AutomationZ Mod Update Auto Deploy (steam workshop)
- AutomationZ Restart Companion (works together with Mod Update Auto Deploy)
- AutomationZ Uploader
- AutomationZ Scheduler
- AutomationZ Server Backup Scheduler
- AutomationZ Server Health
- AutomationZ Config Diff 
- AutomationZ Admin Orchestrator
- AutomationZ Log Cleanup Scheduler
- AutomationZ_Restart_Loop_Guard

Together they form a complete server administration solution.

### 💚 Support the project

AutomationZ tools are built for server owners by a server owner.  
If these tools save you time or help your community, consider supporting development.

☕ Ko-fi: https://ko-fi.com/dannyvandenbrande  
💬 Discord: https://discord.gg/6g8EPES3BP  

Created by **Danny van den Brande**  
DayZ AutomationZ


Part of the **AutomationZ** project  
Built to reduce admin workload and remove unnecessary manual server management.

If this tool saves you time or stress, consider supporting development.
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/R6R51QD7BU)
