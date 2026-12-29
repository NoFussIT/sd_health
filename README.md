# SD Card Health

**A Flipper Zero app that checks your SD card.** It finds fake-capacity cards,
shows what is using your space, finds broken or outdated apps, and tests read
and write speed.

Created by **[NoFussIT](https://nofussit.co.za)**.

![Menu](screenshots/2_menu.png)

## Features

| Check | What it does | Writes to the card? |
|---|---|---|
| **Card info** | Maker, product name, serial, date, size, format, plus warning signs of a fake card. Also shows the firmware version and free RAM | No |
| **Space usage** | Biggest folders and files, space lost to cluster size, and what size card to buy as a replacement | No |
| **App check** | Checks every `.fap` app: corrupt, outdated ("update app" prompt), or needs newer firmware | No |
| **Fake capacity test** | Writes a marker to about 95 spots across the whole card, reads them back, then restores the original data. Finds the card's real size | Briefly (restored and verified) |
| **Read scan** | Reads 1,024 spots across the card and times each one | No |
| **Speed test** | Writes, reads back and deletes a 4 MB test file | Temporary file only |
| **Full check** | Runs all of the above in a row | |

Every result gets a summary screen. Press **Details** for the full report. Results are also
saved to `apps_data/sd_health/report.txt`.

## How the fake capacity test works

Fake cards claim to be bigger than they are (for example "64 GB" when they really hold 16 GB).
Data written past the real size is lost or overwrites older files, so apps and files turn up
corrupt.

The test goes below the filesystem:

1. It unmounts the SD card so nothing else touches it.
2. It picks 48 spots spread evenly across the card and copies each one (512 bytes) into RAM.
3. It writes a unique marker into each spot, then reads them all back. A spot that lost its
   marker, or whose marker turned up at a lower address (wrap-around), is past the real size.
4. It writes the original data back and checks it.
5. If any spots failed, a second round of 47 spots narrows down where the real storage ends.
6. It remounts the card.

No files are moved or created. **Keep the card in and the Flipper powered until it finishes.**

## Screenshots

| | |
|---|---|
| ![Splash](screenshots/1_splash.png) | ![Progress](screenshots/3_progress.png) |
| ![Result](screenshots/4_result.png) | ![Confirm](screenshots/5_confirm.png) |
| ![About](screenshots/6_about.png) | |

## Compatibility

* Flipper Zero (f7 hardware). This is the only Flipper Zero hardware, so every Flipper Zero is covered.
* Built with standard SDK calls only, all checked against the **official firmware** SDK. Works on
  official, Momentum, Unleashed, RogueMaster and other forks.
* A `.fap` must match the firmware's API version. Ready-made builds are in `release/`:
  * `sd_health_ofw_api88.2.fap`: official firmware 1.5.x (API 88.x)
  * `sd_health_momentum_api87.1.fap`: Momentum dev (API 87.x)
* For any other firmware, build it against that firmware's SDK (below).

## Building

```sh
uv tool install ufbt          # or: pip install ufbt
ufbt update --channel=release # official firmware SDK
# Momentum: ufbt update --index-url=https://up.momentum-fw.dev/firmware/directory.json --channel=dev
ufbt                          # builds dist/sd_health.fap
ufbt launch                   # builds, installs and runs on a connected Flipper
```

## Credits

Made by **NoFussIT**, https://nofussit.co.za

Licensed under the MIT licence (see `LICENSE`).
