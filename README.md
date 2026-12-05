# Japan Road Rules Animation

An interactive 3D guide to the rules of the road in Japan — keep left, 止まれ stop
signs, crosswalk priority, railway crossings, expressways, alcohol, phones,
bicycles and more. Every rule is shown as a small animated scene you can scrub
through, alongside the penalty points and the article of the Road Traffic Act it
comes from.

**[▶ Open the guide](https://alzin.github.io/Japan-Road-Rules-Animation/)**

Bilingual: English / 日本語.

Designed for phones and desktops, with bottom navigation on mobile, a searchable
chapter picker, a searchable sign reference, and light and dark themes. Complete
chapters to track your progress; your current chapter and quiz answers are saved
on your device. The 3D viewer leaves normal page scrolling available — tap
**Explore** to look around, then **Done** to return to scrolling. Selecting a
chapter starts its animation automatically. Use the fullscreen button in the
viewer to expand the animation with its captions and playback controls; use the
same button or Escape to exit. The speaker button reads each caption in the
selected English or Japanese language. Reduced-motion preferences pause the
initial lesson on page load, while chapter selections still play immediately.

## Chapters

| # | Chapter | # | Chapter |
|---|---|---|---|
| 1 | Keep left | 9 | Night driving |
| 2 | Speed limits | 10 | Alcohol |
| 3 | Stop means stop (止まれ) | 11 | Phones and seatbelts |
| 4 | Pedestrians first | 12 | Expressways |
| 5 | Signals and turns | 13 | Roundabouts |
| 6 | Who goes first | 14 | Sharing with bicycles |
| 7 | Railway crossings | 15 | Following distance and road rage |
| 8 | Emergency vehicles | 16 | Marks and manners |

Plus a driver-marks reference (wakaba, kōreisha and friends), a guide to the
lines painted on the road, a penalty-points table, a timeline of recent rule
changes, and a quiz to check what stuck.

## Running it locally

There is no build step and no dependencies to install. Keep `index.html` and
`styles.css` together, then open `index.html` in a browser or serve the folder:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

The page pulls [three.js](https://threejs.org/) r128 from cdnjs and two fonts
from Google Fonts, so the 3D scenes need an internet connection the first time.

## Contributing

Issues and pull requests are welcome — especially corrections to the rules,
penalties, or Japanese wording. Content and interaction logic live in `index.html`;
the responsive design system lives in `styles.css`.

Run the narration regression checks with Node.js (no packages to install):

```bash
node --test tests/narration.test.cjs
```

These checks simulate delayed speech cancellation and mobile chapter-picker
events. Also check narration on a real iPhone/iPad: switch chapters quickly while
a caption is speaking, open and close the chapter picker, pause or mute, and
background then return to the page. Only the current scene should be heard, and a
crowded caption should sound only a little brisker than the voice's normal pace:
Apple's engine and Android honour `utterance.rate` far more literally than Windows
voices, so the app asks them for a much smaller value.

## Support the project

If this guide helped you prepare for driving in Japan, you can support it on
[Ko-fi](https://ko-fi.com/alzin),
[PayPal](https://paypal.me/ghaithalzin) or [card via Stripe](https://buy.stripe.com/9B6bJ2e9Deue0PT7nN7N600). Support is optional and buys no priority on
issues or pull requests; corrections to the rules are just as welcome.

## Disclaimer

This is an educational project, not legal advice. Rules and penalties change;
always check the current text of the 道路交通法 (Road Traffic Act) and your local
prefectural police guidance before relying on anything here.

## License

[MIT](LICENSE) © Mohamad Ghaith Alzin
