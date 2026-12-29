# SD Card Health

Check your Flipper's SD card. Find fake cards, see what uses your space, find broken apps and test speed.

Made by NoFussIT (https://nofussit.co.za).

## Checks

- **Card info**: maker, product name, serial number, date, size and format, plus warning signs of a fake card. Also shows firmware version and free RAM.
- **Space usage**: biggest folders and files, space lost to cluster size, and the best size for a replacement card.
- **App check**: finds apps that are corrupt, outdated (they ask for an update), or need newer firmware.
- **Fake capacity test**: finds the card's real size. It writes a marker to about 95 small spots across the card, reads them back, then restores the original data and checks it.
- **Read scan**: reads 1024 spots across the whole card and times each one. Read-only.
- **Speed test**: writes, reads back and deletes a 4 MB test file.
- **Full check**: runs every check in a row.

Each result opens on a summary screen. Press Details for the full report. Results are saved to apps_data/sd_health/report.txt.

## About the fake capacity test

Fake cards claim to be bigger than they are. Files stored past the real size get lost or overwrite older files, so apps and files turn up corrupt.

The test unmounts the card while it runs, so nothing else can touch it. No files are moved or created. Only the tested spots are touched, and each one is restored and checked. **Keep the card in and the Flipper powered until it finishes.**

## Source

https://github.com/NoFussIT/sd_health
