# firstmeet

On 18 December 2022, I went to Dhaka and met Samia for the first time. By then we had been together for 206 days, all of it on calls and texts. That same night, Argentina won the World Cup.

Four years later, I built her this.

**Live:** [dedsecisamood.github.io/firstmeet](https://dedsecisamood.github.io/firstmeet/)

## What it is

A small website that replays that night like a match broadcast. You open it on your phone and go through it in order:

- A matchday ticket you tear to get in
- The 206 days before we met, counted up
- The 2022 final, minute by minute, with our side of the night in between
- One penalty you take yourself. It always goes in.
- The trophy, and her name
- Every day we've been together since 26 May 2022, with a clock that keeps running

## How it's built

One `index.html`. No framework, no build step, no image files.

- Layout and animation are plain CSS
- Interactions are vanilla JavaScript
- The whistle and the crowd are generated live in the browser with the Web Audio API
- Fonts come from Google Fonts

Every match detail is real: kick-off at 21:00 Bangladesh time, the goal minutes, the late save and the winning penalty.

## Run it yourself

```bash
git clone https://github.com/dedsecisamood/firstmeet.git
```

Then open `index.html` in any browser. Best on a phone, with the sound on.

---

Made by Siam, for Samia.
