# Pedal League: Highway Season

A browser racing game for indoor bikes. Strap a cheap Bluetooth sensor to the crank of any exercise or spin bike, and your pedaling drives a rider down a sunset desert highway against five rivals.

**Play:** https://raunakdey.github.io/pedal-league/

It's a single HTML file: no install, no account, no server.

## What you need

- **An indoor bike.** Any bike with a crank arm works, including gym spin bikes with no Bluetooth of their own.
- **A Bluetooth cycling sensor** that uses the standard Cycling Speed and Cadence profile, for example the Magene S3+ (about $17).
- **A browser with Web Bluetooth:**
  - **iPhone / iPad:** use the free **Bluefy** browser from the App Store. Safari and Chrome on iOS can't talk to Bluetooth sensors.
  - **Android, Mac, Windows:** Chrome or Edge.

## Setup

1. **Put the sensor in a mode.** Either mode works:
   - **Cadence mode** (on the Magene S3+, the LED flashes red when the battery goes in).
   - **Speed mode** (green flash). Each crank turn is counted as one pedal stroke.

   On the S3+, take the battery out and reinsert it to switch modes.
2. **Mount it on the crank arm**, near the pedal end, with the rubber pad and strap. Keep it away from the flywheel, because magnets can disturb the sensor.
3. **Don't pair the sensor in your phone's Bluetooth settings.** Close any other cycling app first (Zwift, OneLap and so on). Most sensors accept only one connection at a time.
4. Open the game, tap **Connect sensor**, and choose your sensor. Pedal and check that RPM appears.

No sensor? Tap **Demo mode** to try the game with a slider. Demo races are not saved.

## How it plays

- **Your cadence is your speed.** Pick a **gear** in the lobby: Light (80 RPM ≈ 30 km/h), Medium (60 RPM ≈ 30 km/h, default) or Heavy (48 RPM ≈ 30 km/h). Heavier gear means you can pedal slower with more resistance on the bike.
- **3D ride view** (default): you see the road from the saddle, over your handlebars. Pick **Side view** in the lobby (or tap the view button mid-race) for the classic view.
- **Steering** (3D view only), chosen in the lobby:
  - **Touch:** hold the big ◀ ▶ buttons, or the left or right half of the road.
  - **Tilt:** lean the phone like a steering wheel. "Straight" is how the phone is held when you tap Start (and when you resume from pause).
  - **Auto:** the game steers for you. Just pedal.

  Curves push you wide. Off the asphalt you're 25% slower. Riding 2–12 m behind a rival gives a 4% draft, and if you run right up behind one you're stuck at their speed until you steer around.
- **Races:** 10, 20 or 28 km, at Easy, Normal or Hard.
- **Rivals** each race their own way:

  | Rider | Style |
  |---|---|
  | Hot Rod Hattie | Blasts off the line, fades late |
  | Big Moe | Metronome-steady all race |
  | Night Owl | Hangs back, then closes hard in the last 30% |
  | Razorback | Launches attacks mid-race, then pays for them |
  | Loose Cannon | Unpredictable |

- **Rivals adapt.** Their pace follows the average of your last 3 finished races, so the field gets faster as you do.
- **Your ghost.** Your best time at each distance rides with you as a see-through rider.
- **Season points:** 10 · 8 · 6 · 5 · 4 · 3 for places 1–6. Season 1 ends Jan 11, 2027.
- The screen stays awake during a race where the browser allows it.

## Your data

Everything is saved **only in your browser on your device** (localStorage). Nothing is sent anywhere. A race is saved only when you finish it; abandoned and demo races are not saved.

**Progress & ride log** (button under Start race) records every ride of a minute or more, finished or stopped early, with your cadence every 5 seconds. It charts your average cadence per ride and overlays any two rides' cadence over time. Use **Copy CSV** for a spreadsheet, or **Copy full backup** and paste it somewhere safe. **Restore** puts a backup back.

To keep your history, always open the game in the same browser on the same device, and don't clear that browser's website data.

The page loads its fonts from Google Fonts. That's its only outside request.

## Troubleshooting

| Problem | Fix |
|---|---|
| 3D view looks wrong or is slow | Tap **Side view** during the race, or pick it in the lobby. The previous version is also kept at `index-v4.html`. |
| Tilt steering does nothing | Your browser may not share motion data. Use **Touch**. |
| "This browser has no Bluetooth access" | On iPhone, open the page in Bluefy. |
| Sensor isn't in the list | Spin the crank to wake it. Close other cycling apps. |
| RPM stays at 0 | Check that the sensor is on the crank arm and not near the flywheel. Reinsert the battery and reconnect. |
| "Sensor dropped" | The game reconnects on its own. Keep the phone within a few metres of the bike. |

## Credits

An original game. All riders, names and artwork are fictional and made for this project.
