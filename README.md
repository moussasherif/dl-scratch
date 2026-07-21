# DL/Scratch — Deep Learning, From Zero

An interactive, single-file course that teaches the fundamentals of deep learning from the ground up — from a single brain cell to reading a real Keras MNIST script line by line. No prior math or ML knowledge assumed.

**[▶ Open the course](https://yourusername.github.io/dl-scratch/)** *(enable GitHub Pages, or just open `index.html` locally)*

![status](https://img.shields.io/badge/dependencies-none-brightgreen) ![size](https://img.shields.io/badge/single%20file-HTML%2FCSS%2FJS-blue) ![license](https://img.shields.io/badge/license-MIT-lightgrey)

## What's inside

Ten sections, in order, structured as intuition → formal math → real code:

| # | Section | Highlights |
|---|---------|-----------|
| 00 | Start Here | A live neural network training on XOR in your browser, from random weights |
| 01 | The Neuron | Brain physiology → deriving `z = Σwx + b` → "a neuron is a line" |
| 02 | Neurons ⇄ Logic Gates | Build AND/OR/NAND with sliders, the XOR crisis of 1969 (with proof), depth as the fix |
| 03 | Networks & Forward Prop | Sizing rules, notation, a step-by-step forward pass by hand, the linear collapse |
| 04 | Activation Functions | Interactive grapher with derivatives, vanishing gradients, softmax dissected |
| 05 | Loss Functions | Loss-shape comparison, the lecture's MSE example live, cross-entropy from "surprise" |
| 06 | Training | Gradient descent with divergence regimes, backprop chain rule, batches, overfitting |
| 07 | Evaluation | Regression metrics, confusion matrix, the accuracy paradox |
| 08 | The Code | The full Keras MNIST script explained block by block, with experiments to try |
| 09 | Final Boss | Six multi-section questions |

## Features

- **Zero dependencies.** One HTML file. No build step, no CDN, no internet needed. Every demo is vanilla JS on `<canvas>`/SVG — view-source friendly.
- **15+ interactive demos**: a live-training XOR network, a logic-gate builder with badges, a forward-propagation stepper, a gradient-descent sandbox with all three learning-rate regimes, an overfitting curve explorer, a confusion-matrix lab with an "accuracy paradox" preset, and more.
- **25 quizzes designed to be missed.** Every option — right or wrong — carries an explanation of the mental model that produces it.
- **Beyond-the-slides sections** (marked ⛏): vanishing gradients, dead neurons, symmetry breaking, why cross-entropy beats MSE for classification, early stopping, and the field's 1958→2012 history.

## Run it

```bash
# option 1: just open the file
open index.html

# option 2: serve it
python -m http.server
# → http://localhost:8000
```

## Publish on GitHub Pages

1. Rename `dl-scratch.html` to `index.html` and push.
2. Repo → Settings → Pages → Source: `main` branch, `/ (root)`.
3. Your course is live at `https://<username>.github.io/<repo>/`.

## Origin

Built from the NTI (National Telecommunication Institute) "Introduction to Deep Learning" lecture — 121 slides plus the accompanying `mnist2'.py` — restructured as a guided journey and extended with standard material beyond the slides. All formulas and worked examples from the lecture are reproduced and verified (e.g. J(w=2, b=5) = 47/14 ≈ 3.357).

## License

MIT — use it, fork it, teach with it.
