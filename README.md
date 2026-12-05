# Sydney Metro DVA

A collection of audio clips for recreating Sydney Metro digital voice announcements (DVA). The clips cover station names, common announcement phrases, interchange information and door chimes, and can be pieced together to build full onboard announcements.

## Recordings

All of the voice recordings in this repository were recorded by hand by me, using a Zoom H5 audio recorder. None of them are taken from official Sydney Metro or Transport for NSW sources.

## Folder layout

- `Stations/` - one clip per station name, from Tallawong through to Bankstown (for example `Central.wav`, `Chatswood.wav`, `Martin Place.wav`).
- `Phrases/` - building-block phrases such as "the next stop is", "this stop is", "change for", "doors will open on the left" and "please stand clear, doors closing".
- `Interchange/` - connecting service and landmark announcements, such as train lines, light rail, ferries, shopping centres and the end-of-service message.
- `Chime/` - door chime and doors closing sounds as MP3 files.
- `Chime/Vst & midi/` - the FL Studio presets (`.fst`) and MIDI note files (`.mid`) used to make the chimes.

## Audio format

- Voice clips: WAV, 16-bit PCM, mono, 48 kHz.
- Chimes: MP3, 192 kbps, 44.1 kHz.

## Example

An announcement can be built by playing clips one after another:

1. `Phrases/the next stop is.wav`
2. `Stations/Central.wav`
3. `Phrases/change for.wav`
4. `Interchange/sydney intercity regional and sydney airport trains and light rail services.wav`
5. `Phrases/doors will open on the left.wav`

## License

What the licence covers: my own work in this repo (the FL Studio arrangement, edits, sequencing and documentation). It is released under a Creative Commons 4.0 licence.

What it doesn't cover: the original announcement voice recordings. They don't belong to me. Their owners (Sydney Metro / Transport for NSW and the voice talent) still hold all rights to them, and the Creative Commons licence does not apply to them. They're here for non-commercial fan and hobby use only.

If you hold rights to any of this audio and want it removed, please open an issue and I'll take it down.

This is a fan project and is not affiliated with or endorsed by Sydney Metro or Transport for NSW.
