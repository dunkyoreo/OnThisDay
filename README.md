# [OnThisDay](https://dunkyoreo.github.io/OnThisDay/) 📜

**A fast, single-file explorer for what happened on any day in history.**

Pick a date and see the events, births, deaths and holidays Wikipedia has recorded for it, sorted by era and topic. There's also a quiz if you want to test your history sense.

🔗 **Live site:** https://dunkyoreo.github.io/OnThisDay/

*Honestly, this is a simple idea, and the code was built entirely with AI. But having a clean, quick way to see exactly what happened on this day in history is just really cool.*

---

## ✨ Features

**Browse history your way**
- **Group by Era:** a timeline from the Ancient World to the 21st Century.
- **Group by Topic:** Conflict, Politics, Science & Tech, Exploration, Arts & Culture, Sports, Disaster and Society.
- **Flat list** if you just want to scroll.
- **Topic filter chips** with live counts, plus **newest/oldest sorting** and **search**.

**Four tabs of content**
- 📰 **Events**
- 🎂 **Born**
- 🕯️ **Died**
- 🎈 **Holidays & observances**

**Fun extras**
- ✨ **Spotlight:** a featured event with an image, picked from Wikipedia's curated highlights. Tap *Another* to cycle.
- 🎲 **Random day** and ◀ ▶ day navigation (arrow keys work too).
- 🧠 **Guess the year quiz:** 5 questions per day, streaks, a saved best score and confetti for a perfect run.
- 🔗 **Shareable links:** the URL updates to something like `#03-14`, so you can send a specific day.
- ↗ **Share button** on every card (uses the native share sheet on phones, otherwise copies to the clipboard).

**Built for phones**
- Bottom tab bar within thumb reach, with safe-area support for notches and home bars.
- Horizontally scrolling, pinned topic chips.
- Tap any card to expand it for details and a Wikipedia link.

**Polish**
- Light and dark mode (follows your system, with a manual toggle).
- Skeleton loading states and a retry button if Wikipedia can't be reached.
- Respects `prefers-reduced-motion`.

---

## 🛠️ Tech

- **One file:** `index.html` holds the HTML, CSS and JavaScript. No build step, no dependencies, no frameworks.
- **Fonts:** [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) and [DM Sans](https://fonts.google.com/specimen/DM+Sans) from Google Fonts, with system fallbacks.
- **Storage:** `localStorage` is used only for your theme choice and your best quiz score.

To host it, enable **GitHub Pages** on the repo (Settings → Pages → deploy from the `main` branch, root folder).

## ⚠️ Good to know

- **Topics are auto-detected** with keyword matching on the event text and Wikipedia descriptions. It's pretty good, but a few items will land in the wrong group.
- Content comes straight from Wikipedia, so the quality and coverage of each day depends on what Wikipedia editors have recorded.
- Years before the common era are shown as **BC**.

## 🗺️ Ideas for later

- Filter by a specific century or year range
- Save favourite events
- "Compare two days" view
- Language switcher (Wikipedia offers the feed in many languages)

## Credits

- **Data:** [Wikipedia](https://www.wikipedia.org), available under CC BY-SA


