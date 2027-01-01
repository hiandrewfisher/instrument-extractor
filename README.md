# Instrument Extractor

A free browser tool for extracting playable SFZ instruments, audio samples and MIDI from solo recordings.

## Use

Open the [web app](https://hiandrewfisher.github.io/instrument-extractor/) and choose a local recording. Listen to the reconstruction and export SFZ + MIDI or WAV. You can load an exported SFZ archive, choose a built-in MIDI file, import your own MIDI or play the keyboard. Your browser caches the latest analyses for faster reopening.

## Privacy

Your browser handles extraction and playback. The app runs entirely on the device with zero accounts, analytics, application servers or recording uploads. Recordings, filenames, MIDI imports and reconstructed instruments remain in your browser. Exports save when you request them.

IndexedDB storage holds the latest analyses alongside the public inference runtime. Clear this cache through your browser's site settings.

The app downloads a version-pinned ONNX Runtime Web dependency from jsDelivr or unpkg. The built-in MIDI selection uses its original public file source, with a fallback to the same repository. Asset requests omit credentials and referrers. The original runtime and playback network behavior remains available. A recording or archive is read into browser memory before processing. Hosting and CDN services may receive connection metadata such as your IP address during asset loading.

For a local copy, download index.html from this repository and open it in a modern browser. Internet access supports initial runtime loading and built-in MIDI downloads. Instrument reconstruction quality varies with each recording.

## License

Apache License 2.0. See the repository's license and notice files. Basic Pitch is a Spotify project. ONNX Runtime Web is a separate MIT-licensed dependency. Built-in MIDI files link to their original external source.
