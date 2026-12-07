# New Mac setup prompt

Paste this into Claude Code on a new Mac.

---

I just got a new Mac. Please set it up the way I like it. Check the current state before changing anything, tell me what you did, and tell me which steps I have to finish myself. You can't type my Mac password or approve macOS permission prompts, so tell me when I need to do that.

1. **Zoom backgrounds.** I've downloaded and unzipped my Zoom backgrounds from Downloads. Move the unzipped folder into `~/Documents/backgrounds`, keeping its subfolders. Leave the original .zip where it is. Remove any empty leftover folder from Downloads.

2. **Scroll direction.** Turn off natural scrolling so scrolling is reversed from the macOS default (`com.apple.swipescrolldirection` = false). Tell me to check Trackpad / Mouse settings, and to log out and back in if it doesn't take effect.

3. **Default browser.** Make Google Chrome my default browser. macOS requires me to confirm this myself, so open System Settings → Desktop & Dock and tell me to pick Chrome under "Default web browser".

4. **Okta Verify with fingerprint (Touch ID / Okta FastPass).** Search my work Slack for my IT team's current instructions and give them to me. In general, the steps are:
   1. Install Okta Verify if it isn't installed.
   2. Apple menu → System Settings → Touch ID & Password → Add Fingerprint.
   3. Open the Okta Verify app (menu bar icon), click my account name, and toggle on **Touch ID Confirmation**. A browser opens to authorize it.
   4. Go to my company's Okta sign-in page and choose **Sign in with Okta FastPass**. If it doesn't prompt, choose "Sign in another way" → FastPass.
   5. If it stops working (for example after a password reset through recovery mode, or if the menu bar icon says "Reset"): sign out, choose Reset Okta Verify, set the account up again, and sign in with FastPass again. If I'm locked out, I contact my IT team.

5. **Dock cleanup.** Remove Keynote, Numbers and Pages from the Dock (the bar at the bottom). Back up `~/Library/Preferences/com.apple.dock.plist` first, then restart the Dock. Don't uninstall the apps.

6. **Development folder.** Create `~/Development` in my home directory. All my git repos go there, so clone repos there (including the various-files repo in the next step, instead of a temp folder).

7. **Install my usual apps and files.** Clone https://github.com/jeffkillian/various-files into `~/Development`, read its README, and go through it one item at a time, installing each with Homebrew casks where they exist (Alfred, Rectangle, Caffeine, Keyboard Maestro, Karabiner-Elements, Reflex, Spotify, iTerm2, Fira Code font; `blueutil` is a formula). Skitch is discontinued and has no Homebrew cask, but it's still in the Mac App Store (id 425955336): `mas install` needs my Mac password, so open `macappstore://apps.apple.com/app/id425955336` and tell me to click Get. Then set up the extras: the Alfred workflows in `AlfredWorkflows/`, the Karabiner rules (`caps-lock-to-escape-and-scroll`, `simple-vi-mode-v3-ijkl-remap`, `window-move-between-displays-d-layer`, `window-snap-left-right-f-layer`, `caps-enter-to-cmd-backtick`), oh-my-zsh and zsh-autosuggestions, the `recent` alias from `.bash_profile`, and the VS Code extensions and settings.json from the README. Tell me which steps need me to approve permissions myself.

   Notes from the last run of this step:
   - Karabiner-Elements needs my Mac password (sudo), which you can't type. Install the other apps first and give me `brew install --cask karabiner-elements` to run in my own terminal.
   - My `~/.zshrc` may already have lines in it. Install oh-my-zsh with `RUNZSH=no KEEP_ZSHRC=yes CHSH=no` so it isn't overwritten, then append the oh-my-zsh block (plugins `git zsh-autosuggestions`) and the `recent` alias.
   - The "Bracket Pair Colorizer 2" VS Code extension is deprecated (VS Code does this natively), so skip it. Install GitLens (`eamodio.gitlens`) and ESLint (`dbaeumer.vscode-eslint`) with the `code` binary inside the VS Code app, since `code` isn't on the PATH.
   - Homebrew's PATH isn't in my `~/.zshrc` on a new Mac, so `brew` is "command not found" in my own terminal. Append `eval "$(/opt/homebrew/bin/brew shellenv)"` to `~/.zshrc` before telling me to run any brew command.
   - Karabiner rules: the repo files are single rules, not collections, and the caps-lock one has a `/* */` comment. Strip the comment, keep the caps-lock rule BEFORE the `window-*` and `caps-enter-*` rules (they depend on Caps Lock being turned into Control), wrap all of them in `{"title": ..., "rules": [...]}`, and save to `~/.config/karabiner/assets/complex_modifications/various-files.json`. After I approve the driver extension (System Settings → Login Items & Extensions → Driver Extensions, check with `systemextensionsctl list` that it says "activated enabled") and the Input Monitoring permissions, enable the rules yourself by appending them to the selected profile's `complex_modifications.rules` in `~/.config/karabiner/karabiner.json` (back it up first). Karabiner reloads it automatically, so I don't need to click Add predefined rule. Before enabling the Caps Lock rule, ask me to make sure Caps Lock is OFF. If it was on, it gets stuck on once the key is remapped. To fix that, temporarily remove the Caps Lock rule from `karabiner.json`, have me press Caps Lock once, then put the rule back. Don't also set a Caps Lock simple modification.
   - The Browser Tabs workflow's hotkey is Control + ' (Caps Lock is Control through Karabiner, so I press Caps + '), already set in the `.alfredworkflow` in the repo. Don't change it back to ⌘`. Open tab in new window is Control + T. The README has a Hotkeys section listing every mapping.
   - Alfred replaces Spotlight: disable Spotlight's ⌘Space shortcut (`com.apple.symbolichotkeys` key 64, enabled = 0, then `activateSettings -u`), launch Alfred, and tell me to set Alfred's hotkey to ⌘Space in Alfred Preferences → General. The workflows need the Alfred Powerpack license.
   - Alfred workflow import: opening several `.alfredworkflow` files back to back only imported the first. Instead unzip each one into its own new folder `~/Library/Application Support/Alfred/Alfred.alfredpreferences/workflows/user.workflow.<new UUID>/`, which is what Alfred's import does, and check the names with PlistBuddy.
   - Rectangle should start at login. Setting `defaults write com.knollsoft.Rectangle launchOnLogin -bool true` alone didn't add it, so also add a login item with System Events (`make login item at end with properties {path:"/Applications/Rectangle.app"}`) and verify with `get the name of every login item`. Rectangle also needs Accessibility permission, which I grant. Alfred, Caffeine and Reflex should be login items too (add each the same way and launch it). Keyboard Maestro's macros live on the old Mac, so before wiping it, ask me to File → Export Macros there and import them on the new one.
   - GitHub sign-in: a new Mac can clone public repos but can't push (`could not read Username`). Install the GitHub CLI (`brew install gh`) and tell me to run `gh auth login` myself (GitHub.com, HTTPS, browser login), since you can't enter my credentials. After that, run `gh auth setup-git` too, otherwise `git push` to https remotes still fails with "could not read Username" even though gh is signed in. Do this before pushing anything to my repos.

8. **iTerm2 look.** Use `spooky_doggo.jpg` from the various-files repo as the iTerm2 background image (copy it to `~/Pictures`, stretched to fill the window). Black background, bright cyan directories (ANSI blue and bright blue set to cyan), green prompt arrow (oh-my-zsh robbyrussell theme). Build it as an iTerm2 Dynamic Profile named "Spooky Doggo" in `~/Library/Application Support/iTerm2/DynamicProfiles/` and make it the default profile. Text should be bright: foreground color pure white (1,1,1), ANSI white ~0.97, cyan ~(0.2,0.95,1), green ~(0.3,0.95,0.4). Set `Blend` to 0.16 (the 16 on iTerm's blending slider) over the black background color. To make it the default for every new window, iTerm2 must be QUIT when running `defaults write com.googlecode.iterm2 "Default Bookmark Guid" -string "spooky-doggo-0001"`, because a running iTerm ignores that change. Then relaunch it and check that a new window reports the profile name "Spooky Doggo" (AppleScript: `create window with default profile`, then `profile name of current session of current window`). Existing windows keep their old profile.

9. **Sticky note.** Put the contents of `Various Words` from the various-files repo (my Gmail shortcuts: G I = inbox, Q = new chat, backtick = cycle tabs) into a Stickies note. `open -a Stickies <file.txt>` opens Stickies but you can't confirm a note was made (macOS blocks reading Stickies' data), so also copy the text to the clipboard with `pbcopy` and tell me to paste it into a new note (⌘N, then ⌘V).

10. **Screenshot keyboard shortcuts.** Set these in System Settings → Keyboard → Keyboard Shortcuts → Screenshots (stored in `com.apple.symbolichotkeys`, write all five explicitly, then run `activateSettings -u`; if they don't show up, I should log out and back in):
    - Save picture of screen as a file: ON, ⇧⌘3 (key 28; parameters 51, 20, 1179648)
    - Copy picture of screen to the clipboard: ON, ⌃⇧⌘3 (key 29; 51, 20, 1441792)
    - Save picture of selected area as a file: **OFF**, ⌃⇧⌘4 (key 30; 52, 21, 1441792)
    - Copy picture of selected area to the clipboard: ON, ⇧⌘4 (key 31; 52, 21, 1179648)
    - Screenshot and recording options: ON, ⇧⌘5 (key 184; 53, 23, 1179648)

    So ⇧⌘4 copies the selected area to the clipboard and does not save a file.
