# Taiwanese First: Card Maker (我先是台灣人)

**Make a social media card in your browser. Your words and photos never leave your device.**

The site was made for Taiwan's voting day on 28 November 2026. You type who you are, and it makes a card that says "Before I became a ___, I was Taiwanese first."
It is free, and you don't need to sign up.

### [▶ Make a card](https://taiwan-first-card.pages.dev/)

The site is in Chinese and is designed for phones.

**English** · [繁體中文](README.zh-TW.md) · [Report a problem](https://github.com/ianlkl11234s/taiwan-first-card/issues)

[![The card editor, with a preview on the right](docs/images/editor.jpg)](https://taiwan-first-card.pages.dev/)

## What you can do

- **Write**: use a ready-made line or type your own.
- **Design**: choose from four layouts and seven color sets, or pick your own colors.
- **Decorate**: add a photo and stickers.
- **Save**: export a PNG as a square, a portrait post, a story or a landscape card.

## Your privacy

- The site has no server and no database, and it does not track visitors.
- Your text and photos stay in your browser. They are gone when you reload the page.
- **Fonts come from Google Fonts.** Google can see your IP address and which groups of characters were loaded.
- The host, Cloudflare, may keep basic access logs. These don't include what you wrote.

## How it works

- **Chinese text breaks where it should.** A canvas (the browser's drawing area) can't wrap text by itself. We mark the places where a line may break, keep punctuation off the start of a line, keep English words whole, and then search for the largest size that fits. See [`layout.ts`](src/core/layout.ts).
- **What you see is what you save.** The preview and the exported picture use the same drawing code and the same pixel positions. See [`render.ts`](src/core/render.ts).
- **Saving works on iPhones.** Safari opens the share menu only during your tap. The picture is made at once, without waiting, so the tap still counts. See [`export.ts`](src/core/export.ts).
- **Fonts arrive in pieces.** A full Chinese font is large, so the browser fetches only the characters you typed. The site checks that they have all arrived before it lets you export. See [`fonts.ts`](src/core/fonts.ts).

## Run it on your computer

You need [Node.js](https://nodejs.org) 22. No keys are needed.

```bash
git clone --depth 1 https://github.com/ianlkl11234s/taiwan-first-card.git
cd taiwan-first-card
npm ci
npm run dev
```

Built with React, TypeScript, Vite and Canvas. For code structure, tests and deployment, see the [technical guide](docs/TECHNICAL.md) (in Chinese).

## License

This repository doesn't have a license yet. You can read the code, but please [ask first](https://github.com/ianlkl11234s/taiwan-first-card/issues) if you want to reuse it.

---

A personal project by Migu. Say hello on [Threads](https://www.threads.com/@ianlkl1314).
