# Ray Studio

Describe an animation in a few words, play a song, and watch it move to the music.

Type something like `universe`, `calm ocean at night` or `neon party`. Ray Studio turns the words into a layered, glowing ray animation, suggests songs that match the mood, and pulses to the beat.

**Live demo:** https://itsvedu-1230.github.io/ray-studio/

## Features

- **Describe it in words:** a keyword and synonym parser with typo tolerance, so even a rough description like "galxy" or "pink hart" works. Anything it doesn't recognise still produces a best-guess look.
- **Eight shapes:** heart, circle, flower, star, galaxy, wave, butterfly and infinity, all drawn from math curves.
- **Layered rendering:** gradient rays, echo layers, glow, a pulsing core, drifting particles and beat ripples.
- **Music that reacts:** play your own MP3 or search songs from Audius. The Web Audio API reads the bass and drives the animation.
- **Song suggestions:** the search bar recommends songs that fit the look you described.
- **Full controls:** sliders for rays, layers, glow, pulse, spin and colours.

## Tech

HTML, CSS and vanilla JavaScript in a single file. Canvas 2D for drawing, Web Audio API for beat detection, and the Audius public API for music. No build step and no dependencies.

## Run it

Open `index.html` in Chrome or Edge, or host it with GitHub Pages.

## Optional settings

Near the top of the script in `index.html`:

- `JAMENDO_CLIENT_ID`: add a free Jamendo client ID to include Jamendo songs as well.
- `AI_ENDPOINT`: point this at your own serverless function to let an LLM interpret descriptions.

## Credits

Music is streamed from [Audius](https://audius.co) (and optionally [Jamendo](https://www.jamendo.com)). Each song links back to its source in the player.
