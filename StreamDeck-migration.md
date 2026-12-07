# Moving my Stream Deck setup to another computer

Three pieces: the Work Calendar plugin, the plugin's install, and the two profiles (Work Main, Zoom).
No secrets live in this repo. The profiles contain my private calendar iCal URL, so they are in a private repo.

## 1. Plugin source (private repo `jeffkillian/Work-Calendar`)
```bash
git clone https://github.com/jeffkillian/Work-Calendar ~/Development/Work-Calendar
cd ~/Development/Work-Calendar && git checkout master
brew install node
npm install ws --no-save --no-package-lock   # the only runtime dependency; skip the unused canvas package
# If node says "--use-openssl-ca or --use-system-ca can be used, not both": unset NODE_OPTIONS first.
# If npm points at a private registry, see the repo README for the public-registry workaround.
```

## 2. Install the plugin into Stream Deck
The installed folder is not version controlled; copy from the repo. Quit Stream Deck first.
Copy it, do NOT symlink it: Stream Deck 7 ignores a symlinked plugin folder (actions say "you're missing a plugin"). The folder name must be reverse-DNS: `com.work.calendar.sdPlugin`.
```bash
DEST=~/Library/"Application Support"/com.elgato.StreamDeck/Plugins/com.work.calendar.sdPlugin
mkdir -p "$DEST"
rsync -a --exclude .git ~/Development/Work-Calendar/ "$DEST"/   # includes node_modules
```
Then relaunch (the app is named "Elgato Stream Deck", so `open -a "Stream Deck"` will not work):
```bash
open "/Applications/Elgato Stream Deck.app"
```

## 3. Import the profiles (private repo `jeffkillian/streamdeck-profiles`)
```bash
git clone https://github.com/jeffkillian/streamdeck-profiles ~/Development/streamdeck-profiles
```
Then in Stream Deck: Preferences > Profiles > Restore, and pick the newest `*.streamDeckProfilesBackup` (all profiles at once). Or double-click the single `.streamDeckProfile` files.
If `gh repo clone` fails with "Host key verification failed", use the HTTPS clone above with `git -c credential.helper='!/opt/homebrew/bin/gh auth git-credential' clone ...`.
The profiles already carry the iCal URL, so the calendar buttons should work after import.

## Notes
- Debug log: `~/work-calendar-debug.log`. A burst of `HTTP 429` right after a restart is Google rate limiting and clears itself.
- Plugin loaded? `grep work.calendar ~/Library/Logs/ElgatoStreamDeck/StreamDeck.log` should show "Plugin connected".
- To refresh the profiles later: Stream Deck app > profile menu > Export, then commit to `streamdeck-profiles`.
