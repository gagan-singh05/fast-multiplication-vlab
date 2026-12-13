# Fast Multiplication: Carry-Save and Wallace Tree

Computer Architecture Virtual Lab | Dayalbagh Educational Institute

**Live experiment:** [https://fast-multiplication-vlab.vercel.app/](https://fast-multiplication-vlab.vercel.app/)

This static HTML, CSS and JavaScript experiment teaches unsigned binary multiplication through partial-product generation, column-wise compression and final carry-propagate addition. It uses a DEI Virtual Labs-inspired interface with a full-width simulation workspace.

## Run locally

1. Extract `fast-multiplication.zip` and open the inner `fast-multiplication` folder (the one containing `index.html`).
2. Open `index.html` directly in a modern browser, or open the folder in VS Code and use the Live Server extension (right-click `index.html` > Open with Live Server).
3. Alternatively, if Python is installed, run `python -m http.server 8000` in that folder and visit `http://localhost:8000/`.

No npm installation, build command, backend, database or environment variables are required. Python and Live Server are optional.

## Using the experiment

1. Read Aim and Theory, then attempt the five-question Pretest.
2. Read Procedure and open Simulation.
3. Choose Wallace Tree (parallel) or Sequential carry-save counters. Select 2–8 bits and enter unsigned operands from 0 to 2^n − 1 in decimal or binary. The other representation updates automatically.
4. Click Initialize matrix, Random inputs or select an example preset.
5. Use Next/Previous or Play/Pause; select Slow, Normal or Fast playback. Reset returns to the first step; Run all jumps to the final result.
6. Click a bit to inspect its origin, positional weight and contribution. Follow the highlighted compressor inputs, next-layer outputs, live explanations and execution log.
7. Observe the final binary addition, verified product and comparison of full adders, half adders and reduction levels.
8. Use Full screen to expand the workspace; exit using the button or Esc. Smaller displays may still need scrolling. Use Back to experiment to return to Procedure and complete the five-question Posttest.

## Project structure

```text
fast-multiplication/
├── index.html             # Aim
├── theory.html
├── pretest.html
├── procedure.html
├── simulation.html        # Full-width simulation
├── posttest.html
├── references.html
├── contributors.html
├── feedback.html
├── css/
│   ├── main.css
│   └── lab.css
├── js/
│   ├── engine.js          # Active calculation engine
│   ├── lab.js             # Active simulation UI and playback
│   └── simulation.js      # Additional script retained in archive
├── images/vlabs-logo.png
├── simulation/index.html  # Standalone simulation
├── README.md
└── Project_Report.pdf     # Companion report, add separately
```

## Verification

The following cases were rerun against the uploaded `js/engine.js` using Node.js. Node is only needed for this optional test, not for running the lab.

| Width | A × B | Expected | Wallace | Sequential | Status |
|---|---|---:|---:|---:|---|
| 4 | 13 × 11 | 143 | 143 | 143 | Pass |
| 6 | 63 × 45 | 2835 | 2835 | 2835 | Pass |
| 4 | 0 × 15 | 0 | 0 | 0 | Pass |

```js
const {build} = require('./js/engine.js');
for (const [n,a,b] of [[4,13,11],[6,63,45],[4,0,15]]) {
  for (const mode of ['wallace','csa']) {
    const r = build(a,b,n,mode);
    console.log(n,a,b,mode,r.product,r.product === a*b);
  }
}
```

Run this in a Node REPL started from the project folder (`node`).

## Deploy or update on Vercel

The supplied live URL is listed above. For a new deployment, import the GitHub repository into Vercel, choose framework preset Other, select the directory containing `index.html` as the root, leave build/install commands empty and use `.` as output directory. For an existing Git-connected project, commit and push the updated files to the configured production branch (typically `main`):

```bash
git add README.md Project_Report.pdf
git commit -m "Update virtual lab documentation"
git push origin main
```

Check the deployment dashboard and open the live site after deployment. Do not include `.git` in a clean submission ZIP unless repository history is explicitly required.

## Scope and limitations

- Unsigned 2–8 bit operands; product width is 2n bits.
- Wallace reduction schedules column compressors in parallel layers; the sequential baseline schedules one full adder per level, not a conventional word-wide CSA hardware implementation.
- Counter totals exclude final ripple addition. Reduction levels are logical counts, not measured circuit delays.
- Feedback is a portal link; the offline experiment does not transmit responses.
- The DEI-style shell is a local approximation. Live deployment and cross-device browser interaction were not independently tested for this documentation update.

## Contributors

Dayalbagh Educational Institute

- Subject matter expert: Dr. V Prem Prakash
- Gagan Singh — 2301372
- Gaurav Satsangi — 2301373 

## References

- C. S. Wallace, “A Suggestion for a Fast Multiplier,” IEEE Transactions on Electronic Computers, 1964.
- M. Morris Mano, *Computer System Architecture*, 3rd edition.
- D. A. Patterson and J. L. Hennessy, *Computer Organization and Design*.
