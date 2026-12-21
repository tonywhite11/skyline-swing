# Skyline Swing

A 3D web-swinging game: swing between skyscrapers, crawl up walls, dive off a giant spire and save the city.

**Play:** https://tonywhite11.github.io/skyline-swing/ (PC or Mac with a mouse and keyboard).

![The hero swinging on a web line between glass towers](docs/screenshot.jpg)

## How to play
- **Mouse:** steer. The camera follows behind you by itself; a small circle shows where you're heading.
- **Hold left click:** go. Run, then the hero shoots webs and chains swings by itself.
- **Let go:** fly off the web. **Look down** in the air to dive.
- **Hit a wall:** glancing hits turn into wall-runs, low roofs get vaulted, and looking at a wall climbs it fast and launches you off the top. Look away to leap off.
- **Space** (optional): jump, or let go of a web while it glows gold for a perfect release. Perfects in a row boost you more each time. **C** switches to a mouse-look camera. **Esc** pauses.

## What's in it
- A city of four districts, each with its own look and landmark: the Beacon, the Clock Tower, the Twins and the Sky Wheel
- City missions across the districts: rooftop rescues, thief-drone chases and getaway cars. Finished missions come back as new calls, so there's always a job
- Sparks ✦ for perfect releases, tokens, missions and course medals, spent in the **Locker** on 10 suits and 6 web colours (some earned by finding every token, winning gold on both courses or finishing every mission)
- Seven ranks that unlock longer webs, stronger swings, bigger boosts, a higher top speed and bonus sparks
- 60 rooftop tokens to collect
- Two timed courses with gold, silver and bronze medals: Skyline Run and The Drop

## Saving
Progress saves automatically in your browser on each device. No accounts.

## Tech
A single `index.html` using three.js (in `lib/`). The city, the hero and the moves are all built in code. Deploy = push to `main` (GitHub Pages).
