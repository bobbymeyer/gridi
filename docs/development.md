# development

```sh
npm start
```

```
http://localhost:8080
```

Web MIDI needs a secure context, so use `localhost` or https. Any static server
works; there is nothing to build.

It is published from `main` to <https://bobbymeyer.github.io/gridi/>, which is
the secure context the browser wants and the copy the embed below loads. That
needs Pages switched on once, under Settings → Pages → Build and deployment →
Source: **GitHub Actions**; the workflow cannot do it for itself.

```sh
npm test
```

## tech

Vanilla ES modules. No build, no dependencies. Web Audio for the built-in
voices and the SoundFont player, Web MIDI for output and input. The SoundFont
parser is `src/sf2.js` and touches no browser API, so it is read and checked
outside one.

`npm test` runs 362 tests under `node --test`. `engine`, `model`, `music`,
`rhythm`, `voice`, `sync`, `lfo`, `limits`, `shelf`, `util` and `geometry` have
no DOM, audio or MIDI dependencies and are tested directly; the engine runs
against a fake clock and stub outputs. The synth is checked in a browser at
`tests/audio-check.html`.

Web MIDI: Chrome, Edge, Opera, Firefox 108+. Not Safari and not any iOS
browser, which all run WebKit — those get the built-in voices only.
