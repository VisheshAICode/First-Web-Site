# First Web Site

**I built my first web site. Literally.**

Dawn in a lavender field. A small spider comes down on a thread, spins a complete web and then writes the two words that every programmer writes first: "hello, world". Then the dew falls, the sun rises, and the words light up in gold.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- A web that is built thread by thread: guide threads, frame, spiral, letters
- Real spring physics: 728 knots pull at each other, so the web swings and sags
- A spider with eight legs that step one after the other, and a wave at the end
- Handwriting: the letters are curves, and the spider walks along them
- Hundreds of dew drops that show the landscape upside down, like real drops
- Silk with rainbow colours that change with the camera
- Click on the web to poke it, or move the mouse quickly to make wind
- No image files, no 3D model files, no video footage

## Technologies

JavaScript, Three.js and WebGL (GLSL shaders).

## Dependencies

To watch: nothing to install. You need a current version of Chrome, Edge or Firefox.

To change the code: Node.js 18 or newer. `npm install` downloads Three.js and esbuild.

## Installation

Unzip `First_Web_Site.zip` anywhere.

## Run it

**Easy way:** double-click `index.html`. The finished program is already built in `web.js`, so it also works offline.

**After changing the code in `src`:**

```bash
npm install
npm run build
```

Then reload `index.html`. Or run `npm run watch` and open http://localhost:5173

## Controls

| Control | What it does |
|---|---|
| Click on the web | Poke it |
| Move the mouse quickly | A small gust of wind |
| Drag | Move the camera |
| Scroll | Zoom |
| Buttons, or `1` to `4` | Jump to Thread, Spiral, Hello or Dew |
| `Space` | Pause |
| `R` | Start again |

The page has no sound: the music in the reel was made separately.

## Project structure

```
First_Web_Site/
├── index.html
├── style.css
├── web.js              the finished, built program
├── package.json
├── README.md
└── src/
    ├── main.js         branches, silk, dew, light, controls
    ├── story.js        timing, the path of the spider, camera
    ├── web.js          plan of the web, springs, handwriting
    ├── spider.js       the spider and its legs
    ├── morning.js      the lavender field and the sunrise
    └── finish.js       glow, film colour and grain
```

## What is real, and what is not

- **Real:** the order of work. Garden spiders also start with guide threads and a frame, and lay the sticky spiral from the outside to the inside. The swinging is a simulation of springs.
- **Simplified:** the drops do not bend light exactly; they show a small, upside-down picture of the field. A real spider first makes a temporary spiral, which is left out here.
- **Invented:** the spelling. No spider is known to write "hello, world".

## Make it yours

- Change the words: `[['hello,', .085], ['world', -.40]]` in `src/web.js`. The letters h, e, l, o, w, r, d and the comma are included; draw new ones in `LETTERS`
- More threads: `RAYS` and `TURNS` in `src/web.js`
- Speed of the spider: `around` and `wrote` in `src/story.js`

## Licence note

`web.js` contains Three.js, which is published under the MIT licence.
