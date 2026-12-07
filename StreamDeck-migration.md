# Moving my Stream Deck setup to another computer

Three pieces: the Work Calendar plugin, the plugin's install, and the two profiles (Work Main, Zoom).
No secrets live in this repo. The profiles contain my private calendar iCal URL, so they are in a private repo.

## 1. Plugin source (private repo `jeffkillian/Work-Calendar`)
```bash
git clone https://github.com/jeffkillian/Work-Calendar ~/Development/Work-Calendar
cd ~/Development/Work-Calendar && git checkout master
npm install   # npm may point at the AppFolio private registry; see the repo README for the public-registry workaround
```

## 2. Install the plugin into Stream Deck
The installed folder is not version controlled; copy from the repo. Quit Stream Deck first.
```bash
DEST=~/Library/"Application Support"/com.elgato.StreamDeck/Plugins/com.work.calendar.sdPlugin
mkdir -p "$DEST"
cp -R ~/Development/Work-Calendar/{bin,imgs,libs,plugin,propertyInspector,manifest.json} "$DEST"/
```
Then relaunch (the app is named "Elgato Stream Deck", so `open -a "Stream Deck"` will not work):
```bash
open "/Applications/Elgato Stream Deck.app"
```

## 3. Import the profiles (private repo `jeffkillian/streamdeck-profiles`)
```bash
git clone https://github.com/jeffkillian/streamdeck-profiles ~/Development/streamdeck-profiles
open ~/Development/streamdeck-profiles/*.streamDeckProfile
```
The profiles already carry the iCal URL, so the calendar buttons should work after import.

## Notes
- Debug log: `~/work-calendar-debug.log`
- To refresh the profiles later: Stream Deck app > profile menu > Export, then commit to `streamdeck-profiles`.
