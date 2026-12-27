<p align="center"><img src="docs/assets/banner.png" alt="sample-clojure-make-puyopuyo: A step-by-step tutorial for building a Puyo Puyo game with ClojureScript and Reagent" width="880"></p>
<p align="center"><strong>A step-by-step tutorial for building a Puyo Puyo game with ClojureScript and Reagent</strong></p>
<p align="center"><a href="https://github.com/conao3/sample-clojure-make-puyopuyo/actions/workflows/ci.yml"><img src="https://github.com/conao3/sample-clojure-make-puyopuyo/actions/workflows/ci.yml/badge.svg?branch=master" alt="CI"></a> <a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/sample-clojure-make-puyopuyo" alt="License"></a> <a href="https://github.com/conao3/sample-clojure-make-puyopuyo/stargazers"><img src="https://img.shields.io/github/stars/conao3/sample-clojure-make-puyopuyo?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#quick-start">Quick Start</a> | <a href="#tutorial-stages">Tutorial Stages</a> | <a href="#testing">Testing</a> | <a href="#license">License</a></p>

Building an interactive browser game step by step gives hands-on practice with ClojureScript state atoms, keyboard input, game loops, and Reagent rendering. `sample-clojure-make-puyopuyo` implements a playable Puyo Puyo clone across a 15-stage tutorial powered by ClojureScript, Reagent, and Figwheel.

## Quick Start

Install Java, the Clojure CLI, Node.js, and `pnpm`, then launch the Figwheel development server:

```bash
git clone https://github.com/conao3/sample-clojure-make-puyopuyo.git
cd sample-clojure-make-puyopuyo/sections/section02
pnpm install
make repl-cljs
```

Once compilation finishes, open http://localhost:9500 in your browser to play.

![Puyo Puyo game board running in the browser](images/game.png)

## Tutorial Stages

- `make-puyopuyo.org`: Full 15-stage walkthrough covering board setup, rendering, falling pieces, rotation, collision checks, chain detection, and scoring.
- `sections/section01`: Initial project scaffold for starting from the early stages.
- `sections/section02`: Playable implementation ready to run with Figwheel live reload.

## Testing

Run the test suite from inside a section directory:

```bash
cd sections/section02
make test
```

## License

Source code is licensed under the [Apache License 2.0](LICENSE) (copyright conao3). Game image assets in `resources/public/sega-img/` are subject to [SEGA_License.txt](SEGA_License.txt).
