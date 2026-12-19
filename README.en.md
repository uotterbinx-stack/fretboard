<div align="center">

<img src="icon-192.png" width="72" height="72" alt="Fretboard Map logo">

[Русский](README.md) · **English**

# Fretboard Map

An interactive fretboard trainer for bass and guitar.<br>
Find notes, play scales from any fret, and test how well you know the neck.

**[Open the trainer →](https://uotterbinx-stack.github.io/fretboard/)** · [Install on your phone](#on-your-phone)

**4–6-string bass** · **6–9-string guitar** · **12 or 24 frets** · Works offline after installation

</div>

![E major chord fingering on a six-string guitar in the Studio theme](fretboard-preview.webp)

## What you can do

| Mode | How it works |
| --- | --- |
| **Notes (Ноты)** | Tap any fret to highlight every position of that note across the strings. |
| **Scales (Гаммы)** | Pick a scale and a starting fret. Tap the same root again to cycle through alternate routes when available. Pentatonic scales also have selectable box positions. |
| **Chords (Аккорды)** | See the chord tones and compare fingerings and inversions. |
| **Practice (Тренировка)** | Find the target note on the given string with fretboard labels hidden. |

Choose a standard or alternate tuning, including Drop A for five-string bass, or tune each string manually. Turn note sounds on or off and choose a fretboard theme. The trainer interface is in Russian; the labels above will help you find each mode.

## Try it in a minute

Keep the five-string bass in standard tuning. Choose **Scales (Гаммы) → Major (Мажор)** and tap **fret 8 on the E string**. That note is C. Tap it again to see another way to play C major.

## On your phone

- **iPhone:** open the [trainer](https://uotterbinx-stack.github.io/fretboard/) in Safari, then tap **Share → Add to Home Screen**.
- **Android:** open it in Chrome and choose **Install app** or **Add to Home screen** from the menu.

Open the app from its home-screen icon once while you’re online so it can save the files for offline use. Your preferences are stored locally in the browser or installed app.

<details>
<summary>How the project works</summary>

A static HTML, CSS, and JavaScript app with no build step. GitHub Pages serves the root of the `main` branch. `manifest.webmanifest` makes the app installable, and `sw.js` caches its files for offline use.

</details>
