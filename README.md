# withnate-etsy-photo-check

[![CI](https://github.com/N-Graves/withnate-etsy-photo-check/actions/workflows/ci.yml/badge.svg)](https://github.com/N-Graves/withnate-etsy-photo-check/actions/workflows/ci.yml)

Drop in an Etsy listing photo and see:

- **Whether it is big enough.** Etsy recommends at least 2000 pixels on the shortest side so buyers
  can zoom without it going soft.
- **How it will be cropped.** Etsy shows the first photo in different shapes in different places and
  does not publish the exact crops. The tool shows the three that matter (about 5:4 in search results,
  square on some views, and 4:3 as a safe shape to upload), each with a dashed line 10% in from the
  edges and how much of the photo it cuts off.
- **A 4:3 version to upload**, cropped where you choose with two sliders, at full resolution.

It also notes when a file is over 1 MB, which Etsy suggests staying under for faster uploads.

**Runs entirely in the browser.** No upload, no network requests, no storage. Built for
[withnate.co.uk](https://withnate.co.uk/tools/etsy-photo-check/) as a drop-in: one IIFE, one
stylesheet, and a demo page.

MIT licensed.

## Try it

The live version runs at [withnate.co.uk/tools/etsy-photo-check](https://withnate.co.uk/tools/etsy-photo-check/). Nothing is uploaded: the file stays in your browser.

## Run it locally

Needs Node.js 20 or newer and git.

```bash
git clone https://github.com/N-Graves/withnate-etsy-photo-check.git
cd withnate-etsy-photo-check
npm ci
npm run demo
```

Then open http://localhost:4178/demo/ . The demo page is `demo/index.html`, served with the freshly built files from `dist/`.

To use it on your own site, run `npm run build`, copy the contents of `dist/` to your site, and add the markup described under Integration below.

## Honest about what is known

Etsy's thumbnail crop is not a published number. Its own announcements and sellers' measurements put
the search grid at roughly 5:4, and guides disagree on the best shape to upload. The tool labels each
crop as approximate and recommends keeping the important part inside the 10% margin, which survives
all of them.

## Things the code is shaped around

- **The megapixel ceiling is read from the header before decoding**, so an 80 MP+ file is refused
  with its size named before any memory is spent.
- **Phone photos are decoded with `imageOrientation: "from-image"`**, so a sideways EXIF tag cannot
  rotate the crop.
- **Every crop is clamped inside the photo**, whatever the focus sliders say, including out-of-range
  and non-number values.
- **Races:** each re-render takes a ticket, so dragging a slider cannot leave a stale download behind.

## Integration

Mounts on `data-ep`; does nothing without it. Markup is in `src/markup.html` and `demo/index.html`.

| Attribute | Element | Role |
|---|---|---|
| `data-ep` | any | Mount point |
| `data-ep-drop` | any | Drop zone; must contain an `input[type=file]` |
| `data-ep-status` | any | Reading, refusals |
| `data-ep-summary` | any | Size verdict and file-size note |
| `data-ep-controls` | any | Hidden until a photo loads |
| `data-ep-focus-x`, `data-ep-focus-y` | `input[type=range]` 0-100 | Where the crops are centred |
| `data-ep-crops` | any | The three crop previews |
| `data-ep-download` | `a` | The 4:3 crop as a JPEG |
| `data-ep-reset` | `button` | Clears the photo |

## Commands

| Command | What it does |
|---|---|
| `npm run build` | Build into `dist/` |
| `npm run test` | Run the tests |
| `npm run lint` | Type-check (`tsc --noEmit`) |
| `npm run smoke` | Build, then run the smoke check against the built output |
| `npm run demo` | Build, then serve the demo page locally |
| `npm run prove` | Switch off each guard in turn and confirm a test fails |

## Checks

- `npm test`: 14 tests over `src/plan.ts`.
- `npm run prove`: switches off each of the 9 guards in turn and confirms a test fails. All 9 do.
- `npm run smoke`: no network, no storage, no module syntax, no external URLs, silent with no root
  element, and only `.ep-` classes in the stylesheet.

## Built on

[`@nasdigitaluk/withnate-tool-core`](https://github.com/N-Graves/withnate-tool-core), bundled in.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report a problem or send a change, and [SECURITY.md](SECURITY.md) for reporting a vulnerability privately. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT. See [LICENSE](LICENSE).
