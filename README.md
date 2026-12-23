# Mobile Home Terminal: quick concept

What if a spare phone became a quiet part of the house? This concept turns one into a wall display that stays black until someone walks past, shows the time, date and weather, then goes dark again.

![The terminal awake, next to the prototype controls](screenshots/awake.png)

## Try it

Download the repo and open `index.html` in a browser. There is nothing to install or build.

- Move your cursor over the phone to act as someone walking past. On a touchscreen, tap it.
- Keep still and it fades to black after 5 seconds.
- Use the controls to change the wait, make the room too dark for a camera, or see what happens when the weather is out of date.

| Awake | Resting |
|---|---|
| ![The display showing time, date and weather](screenshots/screen-awake.png) | ![The display fully dark](screenshots/screen-resting.png) |

## Design choices

- **Part of the furniture.** Nearly all black, with small, thin type in one corner. No icons, colour or decoration.
- **Dark by default.** The screen fades in gently when it is needed and is black the rest of the time.
- **Nothing out of date.** If the weather is more than 3 hours old, it is hidden rather than shown wrong.
- **Fewer false wake-ups.** Movement has to last more than an instant before the screen reacts.

## Privacy

The idea was planned around collecting as little as possible:

- Movement would be found by comparing tiny frames in memory, with nothing recorded, saved or sent.
- Weather would come from a public service with no account, using a nearby landmark instead of a home address.
- No analytics, ads or accounts.

This prototype goes further: it uses no camera, stores nothing and makes no network requests.

## Status

Concept only. This repo holds an interactive design prototype, not a finished app. The clock is live and the weather is a sample.

## Built with

One HTML file with plain CSS and JavaScript. The typeface is [Manrope](https://github.com/sharanda/manrope), included under the SIL Open Font License.
