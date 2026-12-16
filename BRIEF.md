# Brief: a 3D retro-TV motion-graphics reel, made entirely in code

Make a vertical promo video, 1080x1920, 30 fps, about 13 seconds, rendered to `out/gpt-tv.mp4` in this folder.
Everything must be made in code: build every 3D object from primitives (boxes, cylinders, rounded shapes, extrusions), draw text on canvases, and synthesize the music and sound effects in code. Do not download 3D models, HDRIs, images, stock footage or music. Fonts from Google Fonts are fine.

Suggested stack: Remotion + @remotion/three + three.js (React). Use something else if you are sure it renders better on this Mac (Intel i9, AMD Radeon Pro 5500M, macOS). Node, npm, python3 and ffmpeg are installed. If Remotion's Chrome renders black frames, try `--gl=angle`.

## Look (the bar to clear)
Glossy, cinematic, always moving. Rounded orange/red and teal retro CRT TVs with chunky knobs and antennas, curved glass screens with scanlines. Strong bloom and glow, depth of field (sharp hero, blurred background), motion blur on fast moves, film grain, chromatic aberration at the edges. Warm orange vs teal colour contrast. Big bold condensed words on the TV screens, glitching in. Hard cuts on the music beat, with a fast camera push or whip into each shot.

## Shots (our own words, in this order)
1. 0–2.2 s · TVs and wooden cubes tumbling through a bright dusk sky above a soft cloud floor. The screens flick through: "NO" → "CAMERA".
2. 2.2–4.2 s · Camera rushes down a neon highway between dark city towers toward a big sign over the road: "NO EDITOR".
3. 4.2–6.0 s · Close-up of one TV with a red screen: "JUST CODE".
4. 6.0–7.8 s · A vintage film camera on a tripod in front of a red stage curtain with spotlights. Its side panel reads "ONE PROMPT"; the reels spin.
5. 7.8–9.6 s · A curved tunnel lined with glowing screens; a hero TV flanked by two round speakers reads "GPT-6.3 ASTRA", and a waveform pulses under it.
6. 9.6–13.0 s · A marquee sign with chasing light bulbs reads "COMMENT", above three TVs that light up one letter each: "G", "P", "T".

## Leave room for captions
The bottom 25% of the frame (y > 1440) will get captions and a presenter avatar added later: keep important words out of it. No watermark, no handle, no logos.

## Audio
A punchy electronic beat around 112 bpm, synthesized in code, plus whooshes on the cuts, a static crackle, and an impact on "COMMENT". Mix it to about -16 LUFS.

## Done means
- `out/gpt-tv.mp4` exists, 1080x1920, about 13 s, with audio.
- `out/stills/` has one PNG per shot, and you have looked at them and fixed anything that is cut off, too dark or unreadable.
- `README.md` says how to re-render it with one command.
