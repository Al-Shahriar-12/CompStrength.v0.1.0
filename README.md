# CompStrength MAS

Free web app for concrete cylinder compressive strength tests, for lab classes and thesis work.

**Open the app:** https://al-shahriar-12.github.io/compstrength-mas/

![CompStrength MAS](preview.png)

## What it does

- **Quick lab mode:** enter the cylinders from one batch and see area, strength, range check and pass or fail as you type.
- **Thesis mode:** keep several mixes and test ages in one project, with mean, SD, CoV and acceptance for each mix.
- **Graphs:** strength by mix with error bars, and strength gain with age.
- **Plot code:** Python (matplotlib) and MATLAB scripts with your own data, at 300 DPI.
- **Exports:** Excel, CSV, printable lab report and a backup file.
- **Units:** SI and Imperial, with no change in results when you switch.

## Checks included

| Check | Standard |
|---|---|
| Two diameters within 2% of each other | ASTM C39 |
| Strength reported to 0.1 MPa or 10 psi | ASTM C39 |
| Companion range: 9.0% / 10.6% for two / three 4 × 8 in. cylinders, 6.6% / 7.8% for 6 × 12 in. | ASTM C39 |
| L/D correction and loading rate | ASTM C39 |
| 3-test average and single test rules | ACI 318, BNBC 2020 |

CompStrength MAS is a study and lab aid. Check results against the current standards before you use them on a real project.

## Your data

Everything stays in your browser on your device. Use **Save backup** in Thesis mode to keep a copy.

## Run it yourself

Download the files and open `index.html`. There is no build step.

## More from MAS Studio

- [Flexure MAS](https://al-shahriar-12.github.io/flexure-mas/): Beam analysis: SFD, BMD, deflection
- [Frame MAS](https://al-shahriar-12.github.io/frame-mas/): 2D frame and truss analysis
- [BNBC Frame MAS](https://al-shahriar-12.github.io/bnbc-frame-mas/): BNBC 2020 frame design assistant
- [Beam-Frame MAS](https://al-shahriar-12.github.io/beam-frame-mas/): Beams and frames in one app
- [Chess MAS](https://al-shahriar-12.github.io/chess-mas/): Tired of solving problems? Play chess
- [Vocab MASter](https://al-shahriar-12.github.io/vocab-master/): Dictionary and thesaurus with Bangla meanings

## License

MIT License, © 2026 MD Al Shahriar. The author photos are not covered by the MIT License. Libraries and fonts keep their own licenses, listed in `THIRD-PARTY-LICENSES.txt`.

If this app helped you, please remember its author in your duas.
