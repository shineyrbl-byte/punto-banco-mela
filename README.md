# Punto Banco Mela

Baccarat with pretend points: Ram against Shyam, and nobody has to think.

**Play it: https://shineyrbl-byte.github.io/punto-banco-mela/**

![Punto Banco Mela](screenshot.png)

## How to play

Say who wins: Ram, Shyam or a tie. The hand nearest to nine wins. 500 pretend points, twenty rounds, no real money.

## How it works

The rules for the third card follow the book. The tests deal 200,000 rounds and get the known numbers: Shyam 45.9%, Ram 44.6%, tie 9.5%.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
