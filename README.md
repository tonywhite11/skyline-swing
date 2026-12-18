# Skyline Swing

A 3D web-swinging game: swing between skyscrapers, crawl up walls, dive off a giant spire and save the city.

**Play:** https://tonywhite11.github.io/skyline-swing/ (PC or Mac with a mouse and keyboard).

![The hero swinging on a web line between glass towers](docs/screenshot.jpg)

## How to play
- **Mouse:** steer. The camera follows behind you by itself; a small circle shows where you're heading.
- **Hold left click:** go. Run, then the hero shoots webs and chains swings by itself.
- **Let go:** fly off the web. **Look down** in the air to dive.
- **Hit a wall:** look at it to climb, look away to leap off.
- **Space** (optional): jump, or let go of a web with a boost and a flip. **C** switches to a mouse-look camera. **Esc** pauses.

## What's in it
- City missions across four districts: rooftop rescues, thief-drone chases and getaway cars
- Ranks that unlock longer webs, stronger swings, bigger boosts and a higher top speed
- 40 rooftop tokens to collect
- Two timed courses with gold, silver and bronze medals: Skyline Run and The Drop

## Saving
Progress saves automatically in your browser on each device. No accounts.

## Tech
A single `index.html` using three.js (in `lib/`). The city, the hero and the moves are all built in code. Deploy = push to `main` (GitHub Pages).
