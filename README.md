# Shkalla

Balkan data for AI: speech, language checks and first-person video, in Albanian and Macedonian. "Shkalla" is Albanian for "the scale".

**Live:** [shkalla.vercel.app](https://shkalla.vercel.app)

![Shkalla: Home](./screenshots/1.webp)

## Why it exists

Many Albanians in the north say *kom me shku*. In the south they say *do të shkoj*. Both mean "I will go". A model that has only learned one can stumble on the other.

![Shkalla: Two ways to say the same thing](./screenshots/2.webp)

## The idea

Every recording comes in four layers:

- **Audio:** uncompressed, one speaker per channel
- **Transcript:** written by a native speaker, with a time for every word
- **Labels:** dialect, region, age group and recording conditions
- **Consent:** a signed form that names AI training as the purpose

![Shkalla: Four layers per recording](./screenshots/3.webp)

<img src="./screenshots/mobile.webp" alt="Shkalla on a phone" width="280">

## Status

Early stage. The site is live and the first Gheg speech sample is being prepared. The waveforms on the site are drawn, not recorded.

## Built with

- HTML, CSS and JavaScript in a single page, with no frameworks
- Self-hosted fonts and no form storage: requests open in your own email app
- Hosted on Vercel

## About this repo

This is a showcase. The source code is private.

Made by [Rron Tuda](https://github.com/rronnnnn). Need data from the region? Write to [rron@highlevel.mk](mailto:rron@highlevel.mk).
