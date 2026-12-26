# TONEGAKKO — An Island of Sound (`0.51` Web)

Play **Tonegakko `0.51` Risograph Edition** directly in your browser: an island of musical creatures where you wake them up, mix their rhythms and moods, and discover 32 hidden styles to invite 14 new friends ashore. The same C99 synth engine and 14 starter sounds as the Brick build, compiled into a single WebAssembly bundle.

**Play live:** https://oodplex.github.io/tonegakko-brick-web/

![14 Tactile 3D-to-Riso Sonari 360-degree turntable](sonari-turntable.gif)

## What's New in `0.51`
- **Send an island as a link:** `ACTIONS`, then `SEND THIS ISLAND`. The link holds the whole island (recorded sounds aside) and nothing is stored on a server. Whoever opens it visits a copy, and can keep it as an island of their own.
- **`CLIP`:** fifteen seconds of the island with its sound, as a square video to save or share.
- **Made for a phone:** upright, every page has its own layout with large controls, and the island can be added to the home screen.
- **Pages redrawn:** `FX` is one landscape that changes with the sound, `SCENES` are postcards of your island, `ARP` is a lily pond, and `STEPS` stands in the sky. The sky, sea and turf of the island are redrawn too.
- **All eleven effects** can be picked by touch and mouse, and the last seconds' changes are kept when the page is closed.

## In `0.49.2`
- **The starter quiz, rewritten:** ten clearer questions, two for each of five leanings (pace, colour, heart, room, touch), and each says whether it is about you or about your ears.
- **Who you are:** after the questions you get a type (THE MIDNIGHT DREAMER, THE GOLDEN TOE-TAPPER and fourteen more), five bars with a line about each, and NOT ME or THAT IS ME!
- **Your band and your fortune:** each creature's card gives a reason that matches your answers, the island's tuning is said in plain words, and a fortune page sends you off with three lines and three lucky things.
- **From `0.49.1`:** chapters 5 and 6 give the tempo and the moods back, LISTEN no longer starts while you read, UNDO works after a slider, SKIP and CHAPTERS AGAIN ask first, and overlapping text is cleared up.

## In `0.49.0`
- **Six chapters that teach as you play:** one creature and one idea of music each: A VOICE, THE BEAT (clap along), A TUNE, HIGH AND LOW (echo me), FAST AND SLOW, GRUMPY OR SUNNY. Each ends with its word in the Book's WORDS page. A short starter quiz picks your band before the boat ride.
- **Record a sound:** give any creature a voice of your own through the microphone.
- **Help that grows:** it starts simple and adds a card with every new thing you unlock.
- **A day on the island:** a 64-bar day with dawn, dusk and night, moments to punch in, seasons, fog, storms and rain. At night the light falls on the buildings and creatures too, and the lanterns glow.
- **Glow, paid every bar:** spend it on lanterns, the bridge and the places.
- **The Sonari walk:** real walking steps instead of floating.
- **Five places to build:** a windmill, lighthouse, workshop, bandstand and observatory, each with its own spot on a reshaped island. Each opens a page of the synth, and the Workshop's shelf sells ten new engines. The Book has a PLAN page.
- **The wardrobe:** a pedlar's boat moors by day with hats, neck pieces, inks and patterns, fitted to each creature. Treats include fireworks, rain or a clear sky, boat paint and parcels, and you can collect sets. The Book has a WARDROBE page.
- **Studio mode, padlocks on pages not open yet, and a position slider on every scrolling list.**

## Controls

### Touch & Mouse (Inside the Frame)
- **Tap** a creature to pick it; tap again to wake it up or put it to sleep
- **Drag** a creature left/right for a new tune and up/down for pitch
- **Slide** any horizontal slide bar on `SOUND`, `SYNTH`, `ENV`, `WOBBLE`, `PATTERN`, `STEPS`, `FX`, `MIXER`, `GLOBAL`, `TEMPO / FX`, or `MENU` (Volume)
- **Tap** any `v` Choice Pill to pick from a clean grid (`VOICE`, `KEY`, `SCALE`, `WANDER`, `TONE`, `PRINT EDITION`, etc.)
- **Right-click** anywhere on the canvas to go back or close an open panel

### Desktop Keyboard
- **`Space`** / **`Enter`**: Play / Pause · **`↑ ↓ ← →`**: Move · **`Shift + ↑ ↓ ← →`**: Edit
- **`D F G H J K L ;`**: Play live scale notes (hold **`'`** for higher notes)
- **`[` / `]`**: Switch pages · **`Tab`** / **`S`**: Actions · **`Esc`**: Back · **`⌘Z` / `Ctrl+Z`**: Undo

### Gamepad & Saves
- **Gamepad:** Any USB or Bluetooth controller works automatically via the browser Gamepad API
- **Saves:** Islands, chapters, Glow, places, the wardrobe, Book discoveries and Print Edition persist automatically in browser storage (IndexedDB)
