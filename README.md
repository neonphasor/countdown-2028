# Time Until Liftoff

A minimal launch countdown showing days, hours, minutes, and seconds until **November 15, 2028 at midnight Pacific time** (America/Los_Angeles, UTC-8).

Live site: https://neonphasor.github.io/countdown-2028/

The background is an eight-second looping video (WebM and MP4) of an upright Falcon 9 venting vapor before launch, excerpted from NASA's Demo-2 camera footage. See [asset provenance](ASSET-SOURCE.md).

The background can be paused, and the choice is remembered on that browser. It starts as a still image, and downloads nothing, for visitors who prefer reduced motion or have data saving turned on. At zero the page shows LIFTOFF for one minute, then counts up as T+. The browser tab title shows the live countdown. A progress bar under the timer shows the weeks left, with a marker for every 100 days left and a 🎉 celebration marker on May 15 and November 15 of each year. Below it, a count of working days left skips today, weekends and US federal holidays (on their observed dates). Holidays declared one-off by executive order are not included.

This is a static site with no build step or dependencies. GitHub Pages publishes the root of the main branch. To preview locally, serve this directory with any static HTTP server.
