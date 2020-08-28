### Where Galaxy stores log files?

**Windows:**

    %programdata%\GOG.com\Galaxy\logs
most commonly in `C:\ProgramData\GOG.com\Galaxy\logs\`

**macOS:**
 
    /Users/Shared/GOG.com/Galaxy/Logs

### How to attach log files in a bug report?
Zip those files:

    plugin-steam-ca27391f-2675-49b1-92c0-896d43afa4f8.log
    GalaxyClient.log

if you have, also those:

    plugin-steam-ca27391f-2675-49b1-92c0-896d43afa4f8.log.1
    plugin-steam-ca27391f-2675-49b1-92c0-896d43afa4f8.log.2
    GalaxyClient.log.0

if you have big library, or over a few thousands of achievements, add ALL files starting with `plugin-steam`.

and upload in your github issue. 

Make sure you do all reproduction steps just before attaching logs, for example;

- if "install button" doesn't work, click it
- if it crashes, just attach logs after a crash
- if there are problems with achievements or imported games, restart Galaxy, and wait about 5 minutes

\** Logs are rolled. That means your newest plugin actions are written into `plugin-<plugin_name>-<guid>.log.txt`. When its size is about 5Mb, it's renamed to `plugin-<plugin_name>-<guid>.log.1`, previous `plugin-<plugin_name>-<guid>.log.1` renamed to `plugin-<plugin_name>-<guid>.log.2` ect.