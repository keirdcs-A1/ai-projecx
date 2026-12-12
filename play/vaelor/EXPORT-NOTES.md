# Vaelor export

Updated 12 December 2026 to the current web version of Vaelor (the `main` branch of the private Vaelor repository, built with `python3 build.py`, file `vaelor.html`). It replaces the 19 November export of the older "Starfall" campaign.

Changes made for this website, and nothing else:
- The Google Fonts links were replaced with the locally bundled fonts in `vendor/fonts.css`, so the game makes no requests to a font provider.
- A Content-Security-Policy was added: scripts and styles come from this page only, images and audio may be generated in the page, and no remote connections are allowed.
- The page title was set to "Vaelor | AI ProjecX".

## Data note

The game saves to this browser's localStorage. Saved data includes the character name entered by the visitor and game progress. Nothing is sent anywhere. Saves from the older Starfall export are not carried over.

## Content and licences

Three.js 0.187.0 is bundled in the page under the MIT licence (`vendor/THREE-LICENSE.txt`). The Barlow, Chakra Petch and JetBrains Mono fonts use the SIL Open Font Licence 1.1 (`vendor/OFL-*.txt`). The rest of the game code, campaign and procedural assets are original project content; no new public licence is granted by this export.

## Checks

Loaded in a headless browser on 12 December 2026: title screen, new campaign and the opening area ran with no console errors and no requests to any other website. A short smoke test does not prove every quest or save works.
