# Frostline

Trace one curve and watch it grow in six directions. Shape a snow crystal, replay its growth and take home a vector drawing.

[Open Frostline](https://winterlabs.srv1165436.hstgr.cloud/frostline/) · [Watch the 42-second film](https://winterlabs.srv1165436.hstgr.cloud/frostline/watch.html) · [Read the project notes](projects/frostline/README.md)

[![Frostline film poster](projects/frostline/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/frostline/watch.html)

Built for [Dev Winter of Creativity](https://devwoc.devpost.com/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/frostline/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/frostline/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py frostline
```

To test the hosted app and film playback, run `python test/flows.py frostline --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/frostline/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/projects/frostline/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/motion/frostline) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/frostline.mp4) or read the [captions](projects/frostline/captions.vtt). The film’s SHA-256 digest is `70bf294d7e7fb3e1b36865e4ea50862062b8036cc781a4afa26a6cca5e550eb7`.
