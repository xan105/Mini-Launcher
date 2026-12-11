About
=====

<p align="center">
  <img src="https://github.com/xan105/Mini-Launcher/raw/main/banner.png" width="384" height="256"/>
</p>

Mini-Launcher is an application launcher with various gaming-related features. <br />
I built this tool as part of my personal game preservation efforts.

Here is a highlight of its features:

  - DLL Injection / ASI plugin loading
  - Lua Scripting
  - Splash screen (optional)
  - Large Address Aware patching
  - Setting environment variables and arguments with expanding variables
  - Setting compatibility flags or Wine/Proton prefix options
  - Set process priority and affinity (pin to specific cores)

🗑 No bloat: a single binary and a config file.

🐧 This software has an emphasis on being compatible with Linux/Proton.
  
💻 This software is for my own personal use but feel free to use it.

Command Line
============

### `--config string` (launcher.json)

File path to the json configuration file to use. Defaults to `launcher.json`.<br />
Path can be absolute or relative (to the current working dir)

### `--wait`

Program will wait for the executable to terminate before exiting.

### `--dry-run`

A flag to help test Lua script.

Program will exit before starting the executable.<br />
Options that could make changes to the file system or registry are skipped.

The integrity check is also skipped, since it must be performed after any configured patches modify the executable on disk.

### `--help`

Display a message box with all the command line arguments and a short description.

Config file
===========

By default, the launcher uses `launcher.json` (you can override it with `--config`).

The configuration is quite flexible, covering everything from process launch parameters to DLL injection and compatibility settings.

There are a lot of options available but depending on your use case you may only need a small subset of them.

_Let's first see an example with Red Alert 3:_

```json
{
  "bin": "Data/ra3_1.12.game",
  "args": "-config \"%CURRENTDIR%\\RA3_%LANGUAGE%_1.12.SkuDef\"",
  "script": {
    "path": "keygen.lua",
    "reg": true
  },
  "addons": [
    { "path": "opencnconline.dll", "required": true }
  ],
  "patch": {
    "laa": true
  },
  "prefix": {
    "overrides": {
      "xinput1_3": "native,builtin"
    }
  }
}
```

ℹ️ For a detailed explanation of each option, see [CONFIG_FILE.md](/CONFIG_FILE.md).

Most options are pretty straightforward and self-explanatory, so you should be up and running quickly.

You can also check the `./example` directory for some examples.

Lua Scripting
=============

Originally this feature was for handling CD Key generation in old games. It has since become quite extensive 😅.

ℹ️ The Lua API provided to the script is documented in [LUA_API.md](/LUA_API.md)

There are also a few examples in `./example` directory.

As explained in [CONFIG_FILE.md](/CONFIG_FILE.md), the main script is specified via the `script` option in the config file:

```json
{
  "script": {
    "path": "launcher.lua",
    "fs": false,
    "net": false,
    "reg": false,
    "exec": false,
    "import": false
  }
}
```

There are permissions for different ressources: filesystem operation, network request, etc. You must explicitly grant access to these resources.

The script runs just before the executable. In some cases, you may want to run some code on exit or when the target process runs.
This can be achieved by leveraging the `wait` option or `--wait` cmdline with callback(s) on event(s) from the `process` module:

```lua
local process = require("process")

process.On("will-quit", function()
  print("Bye bye!")
  -- Do something
end)

process.On("did-start", function()
  print("Running!")
  -- Do something
end)
```

Expanding Variable
==================

List of variables that will get expanded:

- `%APPDATA%`
- `%LOCALAPPDATA%`
- `%PROGRAMDATA%`
- `%DESKTOP%`
- `%DOCUMENTS%`
- `%MUSIC%`
- `%PICTURES%`
- `%VIDEOS%`
- `%DOWNLOAD%`
- `%SAVEGAME%`
- `%HOMEDIR%`, `%USERPROFILE%`
- `%PUBLIC%` 
- `%SYSTEMDIR%`
- `%TEMP%`, `%TMP%`
- `%CURRENTDIR%`: Current working dir of the mini-launcher process
- `%BINDIR%`: Parent dir of the mini-launcher process
- `%PROCESS%`: Absolute path of the the mini-launcher process
- `%USERNAME%`
- `%HOSTNAME%`
- `%LANGCODE%`: User's language as ISO 639 language code (ex: `en`, `fr`, `de`)
- `%LANGUAGE%`: User's language in English (ex: `english`, `french`, `german`)
- `%SCREENWIDTH%`, `%XRES%`: Current primary display horizontal resolution (DPI Aware)
- `%SCREENHEIGHT%`, `%YRES%`: Current primary display vertical resolution (DPI Aware)
- `%SCREENREFRESH%`: Current primary display refresh rate

Steam Loader
============

Mini-Launcher can also be used to help launching games that require the Steam client. This is often referred to as a _"Steam loader"_.

> [!TIP]
> If you have no idea what I'm talking about, I invite you to read [my blog post about it](https://xan105.com/blog/scripting-a-steam-loader-using-gopherlua).

<details>
<summary>You need to combine several options together and use the Lua API</summary>
<br />
*Config file*

```json
{
  "bin": "SteamWorksExample.exe",
  "env": {
    "SteamAppId": "480",
    "SteamGameId": "480",
    "SteamClientLaunch": "1",
    "SteamEnv": "1",
    "SteamPath": "%PROCESS%"
  },
  "script": {
    "path": "steamclient.lua",
    "fs": true,
    "reg": true
  },
  "wait": true
}
```

> [!TIP]
> To force inject steamclient/GameOverlayRenderer dll(s) use the `addons` option.

```json
{
  "addons": [
    { "path": "steamclient64.dll", "required": true},
    { "path": "GameOverlayRenderer64.dll", "required": true}
  ]
}
```

*steamclient.lua*

```lua
local process = require("process")
local steamclient = require("steamclient")

if steamclient.HasGenuineDLL() then
  local backup = steamclient.Backup()
  steamclient.Load() -- auto
  -- or
  steamclient.load({ -- manual override
    appid: "480", 
    dll: "steamclient.dll", 
    dll64: "steamclient64.dll", 
    user: 1999874061
  })
  process.On("will-quit", function() 
    steamclient.Restore(backup)
  end)
 end
```
  
</details>

Fore more details please refer to [CONFIG_FILE.md](/CONFIG_FILE.md) and [LUA_API.md](/LUA_API.md).

Build
=====

- Golang v1.27.x
- [go-winres](https://github.com/tc-hib/go-winres) installed in `%PATH%` env var for win32 manifest & cie

Run `build.cmd` on Windows<br/>
Run `build.sh` on Linux<br/>

Output files are located in `./build/${platform}/${config}`

## Github Actions

- `./.github/workflows/go-build-on-linux.yaml` 
- `./.github/workflows/go-build-on-windows.yaml`

Build all targets (debug and release) and create a release.
