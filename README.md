# Instrument Extractor

A free, browser-based tool for extracting a playable SFZ instrument, samples and MIDI from a recording of a solo instrument.

## Use

Open the [web app](https://hiandrewfisher.github.io/instrument-extractor/), choose a local recording, then listen to the reconstruction and export SFZ + MIDI or WAV. You can also load an exported SFZ ZIP and your own MIDI files, or use the on-screen keyboard.

## Privacy

The application performs extraction and playback locally in your browser. It uses no accounts, analytics, application servers or recording uploads. Audio, imported MIDI, filenames and derived instruments are kept in the tab's memory; downloaded exports are saved only when you request them. The public release removes the previous persistent recording-result cache and remote MIDI sample downloads.

At startup the app fetches a version-pinned ONNX Runtime Web dependency from jsDelivr or unpkg, with credentials and referrers omitted. Once the runtime loads, a restrictive Content Security Policy blocks subsequent external connections before the extraction worker receives the recording. The browser may cache the public runtime assets. The hosting service and dependency CDN may receive ordinary connection metadata (such as an IP address) during page and runtime loading.

For a local copy, download index.html from this repository and open it in a compatible modern browser. An internet connection is required to initialize the public runtime dependency. This is an experimental solo-instrument extraction tool; reconstruction quality varies.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Basic Pitch is credited to Spotify; ONNX Runtime Web is a separate MIT-licensed dependency.
