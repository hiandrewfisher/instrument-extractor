# Instrument Extractor

A free, browser-based tool for extracting a playable SFZ instrument, samples and MIDI from a recording of a solo instrument.

## Use

Open the [web app](https://hiandrewfisher.github.io/instrument-extractor/), choose a local recording, then listen to the reconstruction and export SFZ + MIDI or WAV. You can also load an exported SFZ ZIP, use the built-in MIDI selection, import your own MIDI files, or use the on-screen keyboard. Recent reconstruction results are cached in your browser for faster reopening.

## Privacy

The application performs extraction and playback locally in your browser. It uses zero accounts, analytics, application servers or recording-upload endpoints. Your recordings, filenames, MIDI imports and reconstructed instruments remain in your browser. Exports are saved only when you request them. The local IndexedDB cache stores recent reconstruction results and the public inference runtime; you can clear this storage through your browser's site-data controls.

The app downloads a version-pinned ONNX Runtime Web dependency from jsDelivr or unpkg, and the built-in MIDI selection downloads public demo files from its existing MIDI source. Both requests omit credentials and referrers. A restrictive Content Security Policy limits network connections to these public download paths and local blob URLs. Once the runtime initializes, the dependency-download destinations are additionally restricted. The hosting service and dependency CDN may receive ordinary connection metadata (such as an IP address) during page and public asset loading.

For a local copy, download index.html from this repository and open it in a compatible modern browser. An internet connection is required to initialize the runtime the first time or select a built-in MIDI file. This is an experimental solo-instrument extraction tool; reconstruction quality varies.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Basic Pitch is credited to Spotify; ONNX Runtime Web is a separate MIT-licensed dependency. Built-in MIDI files link to their original external source.
