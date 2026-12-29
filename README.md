# various-files
Various files I use related to programming

This is a repo of various files and programs I use to help make my life easier

## Programs ##

<a href="https://www.alfredapp.com/">Alfred</a> - For productivity and automation

<a href="https://rectangleapp.com/">Rectangle</a> - For easy window movement/resizing

<a href="http://lightheadsw.com/caffeine/">Caffeine</a> - So my computer doesn't fall asleep

<a href="https://evernote.com/products/skitch">Skitch</a> - For easy screenshotting

<a href="https://www.keyboardmaestro.com/main/">Keyboard Maestro</a> - For easy macro/automation

<a href="https://pqrs.org/osx/karabiner/">Karabiner Elements<a> - For customizing keys (hold Caps Lock + D then J/L moves a window between monitors, Caps Lock + F then J/L snaps it left/right (via Rectangle shortcuts; see `window-*` files), Caps Lock + Enter sends Cmd+` for the Alfred Browser Tabs workflow; disable capslock, add s+hjkl as VIM keybinds via <a href="https://ke-complex-modifications.pqrs.org/#personal_tekezo_simple_vi_mode">Simple VI Mode</a>, <a href='https://ke-complex-modifications.pqrs.org/?q=open%20app'>Global app shortcut</a> to open slack)
  
<a href="https://stuntsoftware.com/reflex/">Reflex</a> Makes sure that the media keys ALWAYS control spotify or itunes (and not youtube)



Slack theme: `#04071A,#434f61,#437AAB,#FFFFFF,#434f61,#f4f5f7,#44DB5E,#DB2AA0,#434f61,#f4f5f7`

Updated colors 2026: `#EAEAEA,#B5B5BA,#178F65,#E4A2B6`

## Alfred Workflows

Stored in `AlfredWorkflows/` folder:
- Connect to Logi (requires `blueutil` install)
- Open tab in new window
- Browser Tabs (hotkey changed to Control + ')

Other workflows I like:
- 2fa-read code
- Browser tabs
- Open conference URL

## Terminal
  
<a href="https://www.iterm2.com/">iTerm2</a> - Custom terminal with zShell and oh-my-zsh

<a href="https://github.com/zsh-users/zsh-autosuggestions">zShell auto suggestions</a>

<a href="https://gist.github.com/jordan-brough/48e2803c0ffa6dc2e0bd"> Git recent</a>



## VS Code Extensions ##
Gitlens 

EsLint

Bracket Pair Colorizer 2

<a href="https://github.com/tonsky/FiraCode">Fira Code font</a> (for ligature support)

settings.json: 
```
{
    "workbench.colorTheme": "Monokai",
    "window.zoomLevel": 0,
    "editor.minimap.enabled": false,
    "editor.fontFamily": "Fira Code",
    "editor.fontLigatures": true,
    "workbench.colorCustomizations": {
        "diffEditor.removedTextBackground": "#FF000055",
        "diffEditor.insertedTextBackground":  "#37631a5e"
    }
}
```

## Hotkeys

Everything I have mapped, in plain English. "Caps" means the Caps Lock key.

### Caps Lock (Karabiner-Elements)
Caps Lock is never used as Caps Lock. Karabiner turns it into two keys:

| I do this | I get |
|---|---|
| Tap Caps | Escape |
| Hold Caps | Control |
| Hold Caps + I | Page Up |
| Hold Caps + K | Page Down |

Because holding Caps is just Control, "Caps + something" works as Control + something anywhere, including in Alfred hotkeys. Alfred can't record Caps Lock itself, so I set those hotkeys as Control + key.

### Arrow keys on the home row (Karabiner "Simple Vi Mode v3 (IJKL)")
Hold **S**, then use the I J K L keys as arrows:

| Hold S, then press | I get |
|---|---|
| I | Up arrow |
| K | Down arrow |
| J | Left arrow |
| L | Right arrow |

Other keys (such as B) have extra vi-style jumps in the same rule. The full list is in `simple-vi-mode-v3-ijkl-remap`.

### F3 opens Claude (Karabiner "F3 switches to Claude")
| I press | I get |
|---|---|
| F3 | Switch to the Claude app (launches it if it isn't running) |

F3 normally opens Mission Control. The rule matches both `mission_control` (Apple keyboard) and `f3` (external keyboard). In Claude, ⌘⇧Space opens Quick Entry and ⌘D starts dictation. The rule is in `f3-switch-to-claude`.

### Alfred
| Hotkey | What it does |
|---|---|
| ⌘ Space | Open Alfred (replaces Spotlight, whose shortcut is turned off) |
| Caps + ' (Control + ') | Browser Tabs: search every open tab in Chrome, Arc, Brave, Safari, etc. |
| Caps + T (Control + T) | Open tab in new window |
| Type `Toggle Logi Bluetooth Connection` | Connect to Logi (needs `blueutil`) |

Tab search with only the home row: Caps + ' to open, type to filter, hold S and tap I or K to move, Return to switch tabs.

### Screenshots (System Settings → Keyboard → Keyboard Shortcuts → Screenshots)
| Shortcut | What it does |
|---|---|
| ⇧⌘3 | Save picture of the screen as a file |
| ⌃⇧⌘3 | Copy picture of the screen to the clipboard |
| ⇧⌘4 | Copy the selected area to the clipboard (no file saved) |
| ⌃⇧⌘4 | Turned off |
| ⇧⌘5 | Screenshot and recording options |

### Gmail (turn on keyboard shortcuts in Gmail settings)
| Keys | What it does |
|---|---|
| G then I | Go to inbox |
| Q | New chat |
| ` | Cycle tabs |

### Media keys
Reflex makes play/pause, next and previous always control Spotify or iTunes, never YouTube.

## New Mac setup

[new-mac-setup-prompt.md](new-mac-setup-prompt.md) - a prompt to paste into Claude Code on a new Mac that sets everything up the way I like it.

## Stream Deck

See [StreamDeck-migration.md](StreamDeck-migration.md) for moving my Stream Deck plugin and profiles to a new computer.
