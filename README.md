<div align="center">

<a href="https://filip-kocho.github.io/Quantum-Flux/"><img src=".github/assets/banner.png" alt="Quantum Flux: Collapse quantum dice and reshape reality" width="100%"></a>

<a href="https://filip-kocho.github.io/Quantum-Flux/"><img src="https://img.shields.io/badge/Play-in%20your%20browser-5ad1ff?style=flat-square&labelColor=1a1030" alt="Play in your browser"></a> <img src="https://img.shields.io/badge/Players-2%E2%80%934-4b3b73?style=flat-square&labelColor=1a1030" alt="Players: 2–4"> <img src="https://img.shields.io/badge/Built%20with-JavaScript-4b3b73?style=flat-square&labelColor=1a1030" alt="Built with: JavaScript"> <img src="https://img.shields.io/badge/Status-in%20playtesting-4b3b73?style=flat-square&labelColor=1a1030" alt="Status: in playtesting">

**[Play now](https://filip-kocho.github.io/Quantum-Flux/)** · [How to play](#how-to-play) · [Run it yourself](#run-it-yourself) · [Development](#development)

</div>

## About

> *Control uncertainty. Shape the collapse.*

In the distant future, humanity stopped observing reality and began to write it. Deep in orbit hang the Quantum Reactors — humming engines that hold a thousand possible worlds in superposition, waiting for someone brave enough to choose one.

Roll custom quantum dice, build superpositions, then collapse them onto the shared Quantum Field. Each collapse scores Quantum Potential, recolours the field and expands your vectors. Build an engine from States, Protocols, Circuits and Stabilizers, and manage Instability before the Decoherence track ends the game.

| Players | 2–4 |
| --- | --- |
| **Type** | Dice building, Area control |
| **Ways to play** | Shared screen<br>Computer players<br>Local network, in the desktop app |
| **Built with** | JavaScript, HTML, CSS, Electron |

## Screenshots

| The Quantum Field, your cards and the Collapse Pool | Enter the reactor |
| --- | --- |
| <img src=".github/assets/screenshot-2.jpg" alt="The Quantum Field, your cards and the Collapse Pool"> | <img src=".github/assets/screenshot-1.jpg" alt="Enter the reactor"> |

## Features

- Custom quantum dice with their own action faces
- A shared Quantum Field that changes colour with every collapse
- Vectors that expand, move and conquer
- Engine building with States, Protocols, Circuits and Stabilizers
- Instability and Decoherence: more power always means more risk

## How to play

1. **Roll** your quantum dice and **continue** for as long as you dare.
2. **Collapse** them to lock in a result.
3. **Score** the Quantum Potential (⬢) you generated.
4. **Place** the result on the Quantum Field and **influence** the tiles around it.
5. When the Decoherence track ends, the highest Quantum Potential wins.

Full rules: [Quantum Flux Rulebook](https://filip-kocho.github.io/Quantum-Flux/Quantum%20Flux%20Rulebook.html).

## Run it yourself

The quickest way is to **[play online](https://filip-kocho.github.io/Quantum-Flux/)**. To run your own copy:

Download or clone the repository and open `index.html` in a browser. There is nothing to install, and it works without an internet connection. For the desktop app, which adds local-network play, you need [Node.js](https://nodejs.org):

```sh
git clone https://github.com/filip-kocho/Quantum-Flux.git
cd Quantum-Flux
npm install
npm start
```

## Development

```sh
npm start                # run the desktop app
npm run dist             # build the portable Windows app
```

### Project structure

| Path | What it holds |
| --- | --- |
| `index.html`, `app.js`, `styles.css` | The game |
| `cards.js`, `card-renderer.js`, `cards.css` | Card data and drawing |
| `main.js`, `preload.js` | Desktop app and local-network play |
| `generate-rulebook.js` | Builds the rulebook |
| `assets/` | Artwork |

### Documentation

- [Design overview: card systems, tiles, scoring and roadmap](docs/DESIGN.md)

## Status

Active playtesting. Dice, cards and end-game scoring are still being balanced.

Found a bug or have an idea? [Open an issue](https://github.com/filip-kocho/Quantum-Flux/issues).

## Tekton Games

Part of **[Tekton Games](https://filip-kocho.github.io/tekton-games/)**, a collection of original strategy board games playable in the browser: [Chronotechnia](https://github.com/filip-kocho/chronotechnia) · [Quantum Flux](https://github.com/filip-kocho/Quantum-Flux) · [Rogue Miners](https://github.com/filip-kocho/Rogue-Miners) · [The Mirrors](https://github.com/filip-kocho/The-Mirrors) · [Tides of Ruin](https://github.com/filip-kocho/Tides-of-Ruin) · [Hesperia](https://github.com/filip-kocho/Hesperia) · [Sephturica](https://github.com/filip-kocho/Sephturica) · [Cardice](https://github.com/filip-kocho/cardice).

## Credits and license

Music: "Space Echo" by Centurion_of_war, CC0: [assets/CREDITS.txt](assets/CREDITS.txt).

Game design, rules and artwork © Filip Kochoski. All rights reserved. You are welcome to play; please ask before reusing or redistributing any part of it.
