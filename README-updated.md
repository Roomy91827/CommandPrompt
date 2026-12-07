# CommandPrompt

CommandPrompt is a Roblox command-line-style interface for running client-side commands related to players, character movement, the camera, workspace visuals, and client diagnostics.

**Current version:** 3.7
**Author:** Roomy  
**License:** MIT

## Features

- Draggable command interface with animated opening and closing.
- Command input with aliases, argument validation, and command information.
- Positional and named arguments.
- Builder mode for selecting commands and argument values through dropdowns, with its enabled/disabled state saved between executor runs.
- A first-run introduction prompt for executor users.
- Separate output styles for information, success, and errors.
- Command execution errors are caught with `pcall` and displayed in the interface.
- Errors are also sent to the Roblox output through `warn()`; informational and success messages are sent through `print()`.
- Player lookup, player lists, and player information.
- Toggleable features with stored state, override handling, and cleanup handlers.
- Optional cleanup of selected features when the local character respawns.
- Platform and execution-environment detection.
- Version checking and duplicate-instance handling.
- Optional re-execution after teleporting when supported by the execution environment.
- Adaptive movement that attempts to avoid nearby characters.
- Detailed information about the current Roblox game and server.
- A command to disable an active toggleable command by its name or alias.
- Mobile on-screen controls for supported features.

## Repository files

| File | Purpose |
| --- | --- |
| `CommandPrompt` | Entry-point loader. Downloads and runs the GUI and client scripts. |
| `PowershellGUI` | Builds the PowerShell-styled ScreenGui and its UI elements. |
| `Client` | Contains the command framework, command definitions, and behavior. |
| `Version` | Current release version (`3.7`). |
| `LICENSE` | MIT License. |

## Installation

The `CommandPrompt` loader fetches the other two Lua files from this repository:

```lua
local GUIFile = "https://raw.githubusercontent.com/Roomy91827/CommandPrompt/refs/heads/main/PowershellGUI"
local ClientFile = "https://raw.githubusercontent.com/Roomy91827/CommandPrompt/refs/heads/main/Client"

local GUI = loadstring(game:HttpGet(GUIFile))()
local Client = loadstring(game:HttpGet(ClientFile))()

Client(GUI)
```

Run the loader only in an environment that supports the required functions. `game:HttpGet()` and `loadstring()` are not generally available to ordinary Roblox LocalScripts. CommandPrompt detects executor, Studio, and regular client-script execution, but command availability depends on the environment and the APIs it exposes.

## Opening and controlling the interface

| Input / control | Action |
| --- | --- |
| `Right Alt` | Open the interface on supported keyboard platforms. |
| `D-Pad Up` | Open the interface on supported gamepad platforms. |
| `F6` | Focus the command input while the interface is open on supported keyboard platforms. |
| `Button X` | Focus the command input while the interface is open on supported gamepad platforms. |
| Hide button | Hide the interface. |
| Reopen button | Reopen the interface when hidden; available on supported touch layouts. |
| Settings button | Open interface settings, including Builder mode. |

The interface also provides on-screen controls for supported mobile actions, including forward teleport and right-click/tap teleport when those features are enabled. The `Controls` command displays the controls detected for the current platform.

## Using commands

Enter a command followed by its arguments, separated by spaces. Command names and aliases are case-insensitive.

Examples:

```text
Help
GetPlayerList
GetPlayerInfo PlayerName
GetCommandInfo Teleport
Teleport PlayerName
SetWalkspeed 32 true
Noclip true
Noclip false
AntiIdle true
AntiIdle false
Network
```

Use `Help` to list available commands. Use `GetCommandInfo <Command>` to view a command's description, aliases, arguments, cleanup setting, and overrides.

### Arguments

Arguments can be supplied by position, in the order shown by `GetCommandInfo`, or by name using `Name=Value`.

For example, these are equivalent:

```text
SetWalkspeed 32 true
SetWalkspeed Value=32 Toggle=true
```

Named arguments can be supplied in a different order:

```text
SetWalkspeed Toggle=true Value=32
```

You can use # for Player types, which finds the nearest player.
You can use ? for Player types, which finds a completly random player.

```text
Follow # true
```
```text
Follow ? true
```

Do not supply the same argument more than once. All required arguments must be provided. Player arguments are resolved from the players currently in the server; use the player name expected by the command.

Common argument types:

- `Boolean`: `true` or `false`.
- `Number`: a valid numeric value.
- `String`: text.
- Player arguments: resolved against players in the current server.

Some commands accept multiple arguments; use `GetCommandInfo <Command>` to check their names and order.

### Builder mode

Builder mode lets you assemble a command using dropdowns instead of entering the command and its arguments manually. Choose a command, select values for its arguments, and send it.

Builder mode can be enabled or disabled in Settings. When enabled, command selection and argument entry use dropdowns; when disabled, commands are entered in the text input.

When running in an executor, CommandPrompt saves the Builder mode setting in `CommandPromptBuilderModeState.txt`. If that file exists, Builder mode is enabled on the next execution; disabling Builder mode deletes the file. In Roblox Studio and regular LocalScript execution, this setting is not saved between runs.

## First-run introduction

On the first execution in an executor, CommandPrompt displays an introduction prompt. The prompt is controlled by the `CommandPromptWarning.txt` file:

- If the file does not exist, the introduction prompt is shown.
- CommandPrompt creates the file when it shows the prompt, so it will not automatically appear on later executions.
- This first-run file is only used in executor environments. Studio and regular LocalScript execution do not use it.

The prompt also offers a shortcut to enable Builder mode; Builder mode can still be changed later in Settings.

## Command reference

The following commands are defined in the current `Client` script. Arguments are listed in their expected order.

| Command | Aliases | Arguments | Description |
| --- | --- | --- | --- |
| `LoopCommand` | `loop`, `commandloop` | `Toggle`, `Delay` | Repeatedly runs the last command at the specified delay. The command description warns that it may be buggy. |
| `Teleport` | `Tp`, `Goto`, `Moveto` | `OtherPlayer` | Teleports your character to the specified player. |
| `Hide` | `hidespot`, `flee`, `afkspot`, `afkroom`, `room` | `Toggle` | Teleports your character to a temporary safe space. |
| `PartJump` | `pj`, `jumpplatform`, `infjump`, `infinitejump` | `Toggle` | Creates a temporary platform underneath you when you jump. |
| `AntiIdle` | `antiafk`, `noafk`, `afkoff` | `Toggle` | Attempts to prevent Roblox from disconnecting you for being idle. |
| `RepeatCommand` | `redo`, `again`, `rep`, `twice`, `repeat` | — | Repeats the last executed command. |
| `GetPlayerInfo` | `player`, `playerinformation`, `playerinfo`, `whois`, `who` | `OtherPlayer` | Displays information about a specified player. |
| `GetCommandInfo` | `info`, `gci`, `command`, `commandinfo` | `Command` | Displays information about a command. |
| `Rejoin` | `rj` | — | Attempts to rejoin the current game. |
| `VFowardTeleport` | `vft`, `dash`, `fowardteleport`, `ft` | `Distance`, `Toggle` | Enables forward teleporting with `V` or a supported gamepad input. |
| `RightClickTP` | `rctp`, `clicktp`, `clickteleport`, `rightclickteleport` | `Toggle` | Enables teleporting to the point selected with right-click or a supported gamepad input. |
| `XRay` | `transparency`, `see`, `wallhack` | `Toggle` | Applies transparency to workspace objects. |
| `ESP` | `highlights`, `locations`, `markers` | `Toggle` | Highlights other players and displays character information. |
| `Help` | `cmds`, `commands`, `h` | — | Lists available commands. |
| `Controls` | `getcontrols`, `binds`, `keys`, `keybinds` | — | Displays keybind information. |
| `ServerHop` | `hop`, `move`, `randomserver` | — | Attempts to join a different public server. The operation can fail. |
| `Clear` | `cls`, `empty` | — | Clears the command output. |
| `Freecam` | `fc`, `freecamera` | `Amount`, `Toggle` | Enables a free-roaming camera. |
| `View` | `Watch`, `Inspect` | `OtherPlayer`, `Toggle` | Views another player's character and displays information. |
| `AntiVoid` | `antivoid`, `novoid` | `Toggle` | Creates a part above the world's destroy-height. |
| `Noclip` | `clip` | `Toggle` | Disables character-part collisions. |
| `Orbit` | `circle`, `orb`, `round` | `Distance`, `Player`, `Speed`, `Toggle` | Orbits around a player using the specified distance and speed. |
| `Credits` | `creds`, `cred`, `dev`, `cmdprompt`, `commandprompt`, `prompt` | — | Displays CommandPrompt information. |
| `SetWalkspeed` | `speed`, `walkspeed`, `setspeed` | `Value`, `Toggle` | Sets the player's WalkSpeed. |
| `Fly` | `fly`, `flight` | `Amount`, `Toggle` | Enables or disables flying. |
| `JoinGame` | `place`, `joinplace` | `PlaceId` | Attempts to join a game using its PlaceId. |
| `SetJumppower` | `jumppower`, `setjumppower`, `jump` | `Value`, `Toggle` | Sets the character's jump power. |
| `Follow` | `pointtowards`, `aim`, `point` | `OtherPlayer`, `Toggle` | Points the character toward another player. The command description warns that it can be buggy. |
| `PartWalk` | `partwalk`, `walkpart`, `platformwalk`, `float` | `Toggle`, `Floored` | Creates a platform that stays underneath your character. |
| `SetHipheight` | `hipheight`, `hip`, `sethipheight`, `height` | `Value`, `Toggle` | Sets the character's HipHeight. |
| `Fullbright` | `bright`, `fb` | `Toggle` | Changes lighting to brighten the workspace. |
| `LoadScript` | `loadstring`, `import` | `Script` | Downloads and runs Lua source from a raw file. Only run code you have reviewed and trust. |
| `Reload` | `re`, `restart`, `update` | — | Disconnects active features and reloads CommandPrompt. |
| `GetPlayerList` | `players`, `playerlist`, `getplayers` | — | Lists players in the current server. |
| `Network` | `ping`, `fps`, `lag` | — | Displays network, FPS, memory, and instance diagnostics. |
| `DisableCommand` | `disable`, `stop` | `CommandName` | Finds a command by its name or alias and disables it by setting its `Toggle` argument to `false`. It reports an error if the command does not exist or does not support toggling. |
| `GetGameInfo` | `gameinfo`, `game` | — | Displays detailed information about the current game and server. |
| `IncreasePerformance` | `pingraise`, `fpsboost`, `fpsraise`, `pingboost`, `slowmode`, `boostfps`, `nolag` | `Toggle` | Applies client-side visual/performance changes, including disabling several effects and reducing rendering detail. The current implementation does not restore the original settings when passed `false`. |
| `AvoidCharacters` | `avoid`, `dodge` | `Distance`, `Toggle` | Uses adaptive movement to avoid nearby characters. |

The script also contains hidden commands and easter eggs that are intentionally omitted from this public command reference. These include display-only effects and a test command that deliberately throws an error. `AvoidCharacters` is a toggleable movement feature: its `Distance` argument controls the desired separation from nearby characters, and its movement logic checks surrounding space while attempting to account for nearby character positions. Its behavior can still be affected by obstacles, crowded areas, character physics, and the experience's own movement systems.

Most toggleable commands use a Boolean `Toggle` argument: pass `true` to enable and `false` to disable. `DisableCommand <CommandName>` is an alternative way to disable a command that has a `Toggle` argument. It accepts either the command's full name or one of its aliases.

## Error reporting

Command callback errors are caught by `pcall` in `ExecuteCommand`. When a callback throws an error, CommandPrompt displays the command name and error message in the interface. Error messages are also passed to `warn()` in the Roblox output.

Errors from the override-disconnect and character-respawn cleanup paths are also protected and reported.

`pcall` only catches errors that occur inside the protected function. It does not automatically catch errors from separate asynchronous callbacks such as `task.spawn`, event connections, or `RunService` callbacks. Those operations need their own error handling if their errors should be displayed in CommandPrompt.

A command callback is expected to return a result table. Returning `nil` is reported as an error by the current command framework.

## Execution environments and limitations

CommandPrompt checks whether it is running in an executor, Roblox Studio, or a regular Roblox client-script context.

- **Executor:** The script checks for executor-provided functions, attempts to identify the executor, detects the platform, and retrieves the latest version string from the repository. Features that need executor APIs are available only when the relevant functions exist.
- **Roblox Studio:** The script identifies Studio and reports that command availability is limited.
- **Regular Roblox client:** Executor-specific functionality is unavailable.

Some commands depend on APIs, permissions, or environment-specific functions. Network requests, teleport operations, virtual input, and client-side character changes may fail or behave differently between experiences and execution environments. Client-side changes are not guaranteed to be accepted or replicated by the game's server.

## Safety and responsible use

- `LoadScript` downloads and executes code. Only load scripts from sources you have personally reviewed and trust.
- Review the source code before running CommandPrompt or any scripts it loads.
- Character movement, position, collision, camera, and visibility commands may be restricted by an experience or may conflict with its rules.
- Use the project only in experiences and environments where you have permission to do so.

The project is provided as-is, without a guarantee that every command will work in every environment.

## Version

The current version is **3.7**, matching the `Version` file and the `CVersion` value in `Client`.

## License

This project is distributed under the [MIT License](LICENSE).
