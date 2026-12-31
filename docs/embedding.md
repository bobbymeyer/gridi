# embedding

gridi builds itself into an element, so it can run somewhere that is not its
own page — a note on bobbymeyer.com, for instance.

```js
// Before the import, so the module does not start itself against #app.
window.__gridiEmbedded = true;
const { initGridi, destroyGridi } = await import('https://bobbymeyer.github.io/gridi/src/main.js');

initGridi(element, {
  embedded: true,        // theme the mount, not the host page's <html>
  mark: false,           // drop the lockup, keep the transport
  storagePrefix: 'note:' // its own patch, not the one you are working on
});

destroyGridi();          // stops the clock, the audio and the MIDI ports
```

Every lookup is scoped to the mount, so an embedded copy cannot collect the
host page's elements. Its stylesheet is a whole application's worth of chrome
though — a `*` reset, rules on `html, body` — so mount it in a shadow root and
let the two documents keep their own styling. `tests/embed.html` does exactly
that, and is the check that neither side reaches the other.

Give the mount a height. gridi fills it, and lays itself out to the width it
finds there rather than the window's, so the same copy works in a column of
text and on a phone.

Embedded, gridi waits to be clicked into before it answers the keyboard, the
wheel or a paste, and lets go the moment you click out — a reader is reading,
and a figure that swallows space, ⌘S and the scroll wheel has taken the page
over. On its own page it takes all three from the start.

The SoundFont it ships with is thirty-two megabytes, and it is fetched on the
first press of play rather than on load, so a page that merely mentions gridi
costs its readers nothing.

Open `http://localhost:8080/tests/audio-check.html` for the synth checks, which
need a browser.
