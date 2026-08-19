# Bottomless Cabinet

A tiny local-first app for stashing links, books, and films to look at later.
No account, no cloud, no tracking — just a JSON file on your own disk.

Built with [Neutralino.js](https://neutralino.js.org) (MIT licensed) instead of
Electron, so the packaged app is a few MB, not a few hundred.

## Running from source (dev mode)

Requires [Node.js](https://nodejs.org).

```bash
npm install -g @neutralinojs/neu
neu update      # downloads the Neutralino runtime binaries for your OS
neu run
```

## Building a standalone executable

```bash
neu build --release
```

This produces binaries for Windows / Linux / macOS in the `dist/` folder.
Ship the produced binary together with the `resources/` folder and
`neutralino.config.json` — they need to stay next to each other.

## How storage works

On first run the app keeps `cabinet.json` next to itself. Use **Choose
folder** inside the app to point it at a different folder (handy for moving
between machines, or pointing it at an existing `cabinet.json`). The chosen
location is remembered in `storage-location.txt`, next to the executable.

Both `cabinet.json` and `storage-location.txt` are personal data and are
excluded via `.gitignore` — don't commit your own stash.

## License

The app code here is provided as-is. The bundled `resources/js/neutralino.js`
client library is MIT-licensed by the Neutralino.js project — see
`resources/js/NEUTRALINO_LICENSE.txt`.

### Project Preview
Here is how the application looks in action:
![First screenshot](BC_screen_1.png)
![Second screenshot](BC_screen_2.png)
