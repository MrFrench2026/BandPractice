# Band Practice 🎸

**🎮 Play it:** [https://mrfrench2026.github.io/BandPractice/](https://mrfrench2026.github.io/BandPractice/)

**🌐 Repo:** [https://github.com/MrFrench2026/BandPractice](https://github.com/MrFrench2026/BandPractice)

A resistor color code quiz app for electronics students and hobbyists.

## What it does

Displays a resistor with colored bands and asks you to identify the value. Covers all standard E-series resistor families (E6 through E96) with proper IEC 60063 values.

**Game modes:**
- **Multiple Choice** — tap the correct value from 4 options
- **Keypad** — type the value in ohms, kΩ, or MΩ
- **Lightning Round** — triggered at streak milestones; true/false rapid-fire (3 questions, exit on wrong)

**Features:**
- E-series selector (E6, E12, E24, E48, E96, or random)
- Color legend bar (tap to cycle: labeled → color only → hidden)
- Tap the resistor body to cycle through 4 color themes
- Score and high score (saved in browser cookie)
- Streak counter with celebration overlay
- All settings persisted between sessions (mode, series, legend state, body color)

## How to use

Just open `index.html` in any modern browser — no server, no install, no dependencies.

```
open index.html
```

Or host it anywhere static — GitHub Pages, Netlify, a USB drive.

## Debug / Test mode

Append `?debug=1` to the URL to enable test mode:
- Correct answer is marked with `*` on MC buttons
- Streak celebration triggers every 3 (instead of 10)
- Resistor values cycle through the full E-series table in order

## License

MIT — see [LICENSE](LICENSE)
