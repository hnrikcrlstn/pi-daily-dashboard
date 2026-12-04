# pi-daily-dashboard

A Raspberry Pi dashboard that renders real-time train departures, weather and news headlines directly to a framebuffer display (`/dev/fb0`). The UI text is in Swedish.

## Features

- Real-time SL train departures (southbound and northbound) from a configurable station, fetched from the [Trafikverket open API](https://api.trafikinfo.trafikverket.se/)
- Departure status: on time, delayed (original time struck through), or cancelled, plus a "short train" marker
- Train deviation messages. When there are none, the same area shows news headlines from [SVT](https://www.svt.se/rss.xml) instead
- Weather for two locations (now, in 3 hours, in 9 hours) from [Open-Meteo](https://open-meteo.com/), with day/night icons
- Clock, ISO week number and date
- Resilient rendering. The renderer only reads cache files, so the display keeps updating through network outages. A staleness warning is shown if train data is more than 2 minutes old
- Night mode: the screen is dimmed during configurable hours
- Reduced train polling during configurable low-traffic hours at night
- Low SD card wear: all runtime files (caches, logs, rendered image) are written to a RAM-backed tmpfs mount

## Project structure

```
train.py         # Long-running loop: fetches and parses train data from Trafikverket
renderer.py      # Long-running loop: reads cache files, draws the image, writes to the framebuffer
weather.py       # One-shot: fetches and parses weather for both locations
news.py          # One-shot: fetches SVT headlines
utils.py         # Shared helpers (atomic JSON writes, cache loading, time-window check)
config.py        # Your local configuration (not committed, create it from config.py.example)
config.py.example# Template for config.py
icons/           # Weather icons
```

### Data flow

```
Trafikverket API      Open-Meteo API       SVT RSS
       │                    │                 │
    train.py            weather.py          news.py
 (loop, ~20 s)       (systemd timer)    (systemd timer)
       │                    │                 │
train_cache.json            │                 │
       │                    │                 │
parsed_train_cache.json  weather_cache.json  news_cache.json
       │                    │                 │
       └────────────────────┼─────────────────┘
                       renderer.py
                    (loop, ~8 s)
                            │
                        /dev/fb0
```

All cache files are written atomically (temp file + `os.replace`), so the renderer never reads a half-written file.

### How the processes are run

| Script | Type | Interval | Started by |
|---|---|---|---|
| `train.py` | Long-running loop | `TRAIN_SLEEP_DURATION` (20 s), or `LOW_INTENSE_API_CALLS_FREQUENCY_MINUTES` during the low-intensity window | Manually in the background (`python3 train.py &`) with a restart daemon |
| `renderer.py` | Long-running loop | `DRAW_IMAGE_UPDATE_FREQUENCY_SECONDS` (8 s) | Manually in the background (`python3 renderer.py &`) with a restart daemon |
| `weather.py` | One-shot | Every 30 min | systemd timer |
| `news.py` | One-shot | Every 30 min | systemd timer |

`renderer.py` also calls `weather.main()` itself as a fallback if the weather cache is missing or incomplete.

## Requirements

- Python 3.12+ (the code uses nested same-type quotes in f-strings, which requires 3.12)
- A Raspberry Pi (or any Linux system) with a framebuffer display at `/dev/fb0`
- The user running the renderer must be in the `video` group to write to the framebuffer without root:
  ```bash
  sudo usermod -aG video $USER
  ```
- Noto Sans Mono fonts. Set `FONT_DIR` in `config.py` to the directory where they are installed:
  ```bash
  sudo apt install fonts-noto-mono
  ```

### Python dependencies

```bash
pip install pillow numpy requests python-dotenv xmltodict
```

## Setup

1. Clone the repository and create a virtual environment:
   ```bash
   git clone <repo-url> ~/dashboard
   cd ~/dashboard
   python3 -m venv venv
   source venv/bin/activate
   pip install pillow numpy requests python-dotenv xmltodict
   ```
2. Create your configuration from the template:
   ```bash
   cp config.py.example config.py
   ```
3. Create a `.env` file in the project root:
   ```
   TRAFIKVERKET_API_KEY=your_api_key_here
   PROJECT_FOLDER=/mnt/dashboard-ram
   ```
   - API keys can be requested for free at [trafikinfo.trafikverket.se](https://api.trafikinfo.trafikverket.se/).
   - `PROJECT_FOLDER` is the **runtime folder** where cache files, logs and `output.png` are written. It should point to a tmpfs (RAM) mount, see [Runtime folder in RAM (tmpfs)](#runtime-folder-in-ram-tmpfs). It defaults to `.` (the current directory) if not set, which writes to the SD card.
4. Run every script from the project root (or set `WorkingDirectory` in the service files). The icon directory (`icons/`) is resolved relative to the working directory.
5. Test each part manually before scheduling:
   ```bash
   python3 weather.py
   python3 news.py
   python3 train.py      # runs until stopped with Ctrl+C
   python3 renderer.py   # runs until stopped with Ctrl+C
   ```

## Runtime folder in RAM (tmpfs)

The scripts write frequently: `train.py` rewrites two cache files every 20 seconds, and `renderer.py` saves `output.png` every 8 seconds. To avoid wearing out the SD card, everything that is written at runtime goes to `PROJECT_FOLDER`, which should be a RAM-backed tmpfs mount. The code itself stays on the SD card.

Add a mount to `/etc/fstab` (adjust the path, size and uid/gid to your setup; check your uid with `id pi`):

```
tmpfs  /mnt/dashboard-ram  tmpfs  defaults,noatime,nosuid,nodev,size=32m,mode=0755,uid=1000,gid=1000  0  0
```

Create the mount point and mount it:

```bash
sudo mkdir -p /mnt/dashboard-ram
sudo mount /mnt/dashboard-ram
df -h /mnt/dashboard-ram   # verify it shows as tmpfs
```

Then set `PROJECT_FOLDER=/mnt/dashboard-ram` in `.env`.

What lives in the runtime folder:
- Cache files (`train_cache.json`, `parsed_train_cache.json`, `train_station_names_cache.json`, `weather_cache.json`, `news_cache.json`)
- `output.png`
- `logs/`

Things to be aware of:
- **Everything in the folder is lost on reboot or power loss.** After a reboot the display stays mostly empty until `train.py`, `weather.py` and `news.py` have each written their cache again. Headlines and weather can take up to one timer interval to appear unless you trigger them manually (see [Verify](#verify)). `renderer.py` also calls `weather.main()` itself as a fallback when the weather cache is missing.
- **Station names are re-fetched after a reboot**, because `train_station_names_cache.json` is also in the runtime folder. This costs one API call (plus `API_COURTESY_WAIT_SECONDS`) per destination station.
- **Logs are not persistent.** Copy `logs/` elsewhere if you need history across reboots. They are rotated daily and 7 days are kept, which is small enough for a 32 MB tmpfs.
- **Scripts must start after the mount exists.** The systemd units below use `RequiresMountsFor=/mnt/dashboard-ram`. For the manually started processes, make sure your restart daemon starts them after the mount is up.
- **Icons are not affected.** `icons/` is read from the working directory (the project folder on the SD card), so start the scripts from there.

## Configuration

All settings live in [`config.py`](config.py.example). The most commonly changed ones:

| Constant | Default | Description |
|---|---|---|
| `TRAIN_STATION_SIGNATURE` | `Upv` | Trafikverket location signature for your station |
| `NORTHBOUND_STATIONS` | `['U', 'Mr', 'Arnc', 'Kn', 'Rs']` | Station codes considered northbound endpoints |
| `RELEVANT_TRAIN_COUNT_SOUTH` | `4` | Number of southbound departures to display |
| `RELEVANT_TRAIN_COUNT_NORTH` | `2` | Number of northbound departures to display |
| `TRAIN_SLEEP_DURATION` | `20` | Seconds between train data fetches |
| `TRAIN_CUTOFF_TIME` | `-60` | Seconds after departure that a train is still shown |
| `TRAIN_STATION_MAX_CHARACTERS` | `13` | Max characters of the destination name shown |
| `UNIMPORTANT_MESSAGES` | (list) | Trafikverket deviation texts that are ignored |
| `SHORT_TRAIN_MARK` | `Kort tåg` | Deviation text that marks a short train |
| `LOW_INTENSE_START_TIME` / `LOW_INTENSE_END_TIME` | `01:00` / `05:00` | Window where train polling is reduced |
| `LOW_INTENSE_API_CALLS_FREQUENCY_MINUTES` | `10` | Minutes between train fetches in that window |
| `REQUESTS_TIMEOUT_DURATION` | `15` | HTTP timeout (seconds) for weather and news |
| `WEATHER_GPS_PRIMARY_LOCATION` / `WEATHER_PRIMARY_LOCATION_NAME` | Upplands Väsby | Coordinates (query string format) and label of the first weather row |
| `WEATHER_GPS_SECONDARY_LOCATION` / `WEATHER_SECONDARY_LOCATION_NAME` | Stockholm city | Coordinates and label of the second weather row |
| `DAY_NIGHT_BREAKPOINT_START` / `DAY_NIGHT_BREAKPOINT_END` | `6` / `21` | Hours between which day icons are used |
| `NEWS_HEADER_TEXT` | `Nyheter` | Heading above the news headlines |
| `TRAIN_DEVIATION_HEADER_TEXT` | `FÖRSENINGAR` | Heading above train deviation messages |
| `MONITOR_RESOLUTION_WIDTH` / `MONITOR_RESOLUTION_HEIGHT` | `600` / `1024` | Display size in pixels |
| `MONITOR_BPP` | `16` | Framebuffer colour depth (16 or 32) |
| `MONITOR_FB_PATH` | `/dev/fb0` | Path to the framebuffer device |
| `MONITOR_IMAGE_ROTATION` | `-90` | Rotation applied before writing to the framebuffer |
| `DRAW_IMAGE_UPDATE_FREQUENCY_SECONDS` | `8` | Seconds between renders |
| `NIGHTTIME_BRIGHTNESS_LEVEL` | `0.05` | Brightness multiplier at night (1.0 = unchanged) |
| `NIGHTTIME_BRIGHTNESS_REDUCTION_START` / `..._STOP` | `23:00` / `07:00` | Window where the screen is dimmed |

Layout constants (section heights, paddings, columns/rows, icon size) are in the "Sizing for renderer" block of `config.py.example`.

The news and weather refresh intervals are controlled by the systemd timers below, not by `config.py`.

## Running

### Scheduled jobs: weather and news (systemd)

Adjust `User`, `WorkingDirectory` and paths to match your setup.

`/etc/systemd/system/weather-poll.service`
```ini
[Unit]
Description=Fetch weather data
Wants=network-online.target
After=network-online.target
RequiresMountsFor=/mnt/dashboard-ram

[Service]
Type=oneshot
User=pi
WorkingDirectory=/home/pi/dashboard
ExecStart=/home/pi/dashboard/venv/bin/python /home/pi/dashboard/weather.py
```

`/etc/systemd/system/weather-poll.timer`
```ini
[Unit]
Description=Fetch weather every 30 minutes

[Timer]
OnBootSec=1min
OnUnitActiveSec=30min
Persistent=true

[Install]
WantedBy=timers.target
```

`/etc/systemd/system/news-poll.service`
```ini
[Unit]
Description=Fetch news headlines
Wants=network-online.target
After=network-online.target
RequiresMountsFor=/mnt/dashboard-ram

[Service]
Type=oneshot
User=pi
WorkingDirectory=/home/pi/dashboard
ExecStart=/home/pi/dashboard/venv/bin/python /home/pi/dashboard/news.py
```

`/etc/systemd/system/news-poll.timer`
```ini
[Unit]
Description=Fetch news every 30 minutes

[Timer]
OnBootSec=1min
OnUnitActiveSec=30min
Persistent=true

[Install]
WantedBy=timers.target
```

Activate the timers:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now weather-poll.timer
sudo systemctl enable --now news-poll.timer
```

### Long-running processes: train and renderer

`train.py` and `renderer.py` run their own loops and are started in the background from the project root:

```bash
cd /home/pi/dashboard
source venv/bin/activate
python3 train.py &
python3 renderer.py &
```

### Verify

```bash
# Timers: last and next run
systemctl list-timers weather-poll.timer news-poll.timer

# Trigger a one-shot run manually
sudo systemctl start weather-poll.service
sudo systemctl start news-poll.service

# Check the service output
journalctl -u weather-poll.service -u news-poll.service -n 50

# Check that the long-running processes are alive
pgrep -af "train.py|renderer.py"
```

## Logs

Each script writes a daily-rotating log (7 days kept) to `$PROJECT_FOLDER/logs/` (in RAM, so cleared on reboot) and also prints to stdout:

| File | Written by |
|---|---|
| `dashboard-trains.log` | `train.py` |
| `dashboard-renderer.log` | `renderer.py` |
| `dashboard-weather.log` | `weather.py` |
| `dashboard-news.log` | `news.py` |

## Cache files

Written to `$PROJECT_FOLDER` (the tmpfs runtime folder) and safe to delete (they are recreated on the next run, and are lost on every reboot):

| File | Written by | Description |
|---|---|---|
| `train_cache.json` | `train.py` | Raw API response from Trafikverket |
| `parsed_train_cache.json` | `train.py` | Parsed and normalised departures and deviations |
| `train_station_names_cache.json` | `train.py` | Station name lookups, to avoid repeated API calls |
| `weather_cache.json` | `weather.py` | Parsed weather for both locations |
| `news_cache.json` | `news.py` | Latest news headlines |
| `output.png` | `renderer.py` | Last rendered display image |

## Behaviour notes

- **Message area:** the area below the departures shows train deviations when there are any, otherwise news headlines.
- **Staleness warning:** if `parsed_train_cache.json` is older than 2 minutes, a "Tågtiderna uppdaterades" footer is shown. This is expected during the low-intensity window, because train polling then happens every `LOW_INTENSE_API_CALLS_FREQUENCY_MINUTES` minutes.
- **Night dimming:** the dimming window (`NIGHTTIME_BRIGHTNESS_REDUCTION_*`) is independent of the low-intensity polling window (`LOW_INTENSE_*`).
- **Missing config.py:** `config.py` is git-ignored. If a script fails with `ModuleNotFoundError: No module named 'config'`, copy `config.py.example` to `config.py`.

## Resources

Weather icons from https://github.com/Makin-Things/weather-icons

## License

See [LICENSE](LICENSE).