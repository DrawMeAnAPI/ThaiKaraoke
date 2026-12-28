# ThaiKaraoke

A karaoke-style player for learning Thai from songs. Each line appears in sync with the audio, in three forms: **Paiboon** phonetics, **Thai** and **English**.

It is a single HTML page with no dependencies and no build step, and it works offline.

![The player on a computer](docs/player.png)

## Features

- The current line is large and in the middle, with the previous and next lines around it. Click a line to jump to it.
- Play, pause, skip 5 seconds, go to the previous or next line, or drag the progress bar.
- Repeat a line, and slow the song to 0.5× or 0.75× without changing the pitch.
- Song selector with cover pictures.
- Countdown during intros and instrumental breaks.
- Three color sets.
- Fits phones and computers.

| Ocean | Lotus | Phone |
|---|---|---|
| ![Ocean colors](docs/ocean.png) | ![Lotus colors](docs/lotus.png) | <img src="docs/phone.png" alt="On a phone" width="200"> |

## Try it

Download or clone the repo and open `index.html` in a browser.

It comes with one 30-second demo, *Chiang Mai Morning*, written for this project. Nobody sings on it: a synth plays one note per syllable, and each note bends to follow the Thai tone of that syllable.

## Keyboard

| Key | Action |
|---|---|
| Space | Play or pause |
| ← / → | Back or forward 5 seconds |
| ↑ / ↓ | Previous or next line |
| R | Repeat the current line |

## Add a song

Put the audio file, and a cover picture if you have one, in `songs/`. Then add an entry to `songs.js`:

```js
window.SONGS = [
  {
    thai: "เช้าวันใหม่ที่เชียงใหม่",
    paiboon: "cháao wan mài tîi chiang-mài",
    english: "Chiang Mai Morning",
    artist: "ThaiKaraoke demo",
    audio: "songs/chiang-mai-morning.m4a",
    cover: "songs/chiang-mai-morning.png",  // optional
    ratio: 1.7778,                          // cover width / height
    rows: [
      { paiboon: "", english: "[Intro]", thai: "", start: 0 },
      { paiboon: "cháao wan mài tîi chiang-mài", english: "A new morning in Chiang Mai", thai: "เช้าวันใหม่ที่เชียงใหม่", start: 5.71 }
    ]
  }
];
```

- `start` is in seconds, and rows go in time order.
- A row with no Thai is a section label. If nothing is sung for a while after it, the player shows a countdown.
- Use M4A (AAC) or a constant-bitrate MP3. With variable-bitrate MP3s, browsers can land up to a second away from where they say they are, which puts the lyrics out of sync.

Only publish songs and lyrics that you have the right to share.

## License

The code and the demo song, including its lyrics and picture, are under the [MIT license](LICENSE).

The page embeds subsets of [Montserrat](licenses/Montserrat-OFL.txt) and [Noto Sans Thai Looped](licenses/NotoSansThaiLooped-OFL.txt), both under the SIL Open Font License.
