<a href="https://omizoomi.github.io/avefold-profile-card/">
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/OMIZOOMI/avefold-profile-card/main/assets/lakeside-mobile.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/OMIZOOMI/avefold-profile-card/main/assets/lakeside.png">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/OMIZOOMI/avefold-profile-card/main/assets/lakeside-mobile.gif">
    <img src="assets/lakeside.gif" width="100%" alt="Open Om Sawkare’s interactive profile card beside a mountain lake. A clock sits behind the ridge, ducks paddle past a timber cabin, and daylight fades to a moonlit autumn evening.">
  </picture>
</a>

<div align="center">

# AveFold · Lakeside profile card

[**Explore the live lake ↗**](https://omizoomi.github.io/avefold-profile-card/) &nbsp; · &nbsp; [View the source](./index.html) &nbsp; · &nbsp; [My portfolio ↗](https://omsawkare-portfolio.vercel.app/)

</div>

I built this profile card for AveFold. The clock behind the ridge keeps Bengaluru time. You choose the light.

**Try this first.** Switch to Day and move close to the ducks. Watch the ducklings follow the mallard around your pointer. Switch back to Night and give them a few seconds to find their sleeping spot by the reeds.

## Around the lake

| Control | What happens |
| --- | --- |
| <kbd>T</kbd> &nbsp; Theme | Trade the green valley for a lantern-lit autumn shore. Your choice is saved locally. |
| <kbd>M</kbd> &nbsp; Sound | Turn on the sound effects, then tap the maple, reeds, or lake. Sound starts off. |
| <kbd>C</kbd> &nbsp; Copy | Copy my email address. |
| **Select a skill** | Open a short project note with links to the work behind it. |
| **Tap the cabin** | Watch the windows brighten and the chimney smoke curl. |

## Under the glass

Everything the page needs lives in [**one HTML file**](./index.html). SVG draws the landscape, Canvas animates the wildlife and reflections, and Web Audio synthesizes the sounds. The profile stays in the DOM so its text, links, and controls remain accessible by keyboard.

Open `index.html` in a browser to run it offline. No install or build step is required. The files in [`assets/`](./assets/) are previews for this README only.

The scene follows your device’s reduced-motion preference. For optional phone tilt, open the [HTTPS demo](https://omizoomi.github.io/avefold-profile-card/) and allow motion access if prompted.
