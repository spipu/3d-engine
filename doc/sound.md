# Sound

[← Documentation](./README.md)

All sound goes through one shared AudioContext with two volume buses, music and effects. Effects are PCM samples kept in memory; music is song bytes read by a synth plugged into the music player.

## Sound engine

- `new SoundEngine()` creates the page's AudioContext (`getContext()`) and two gain buses wired to the speakers (`getMusicBus()`, `getEffectsBus()`).
- The context starts suspended: buffers can be built, nothing plays. `installUnlockListeners()` resumes it on the first pointer or key press; `unlock()` does it from your own event handler.
- `isRunning()`, `onRunning(callback)` (called each time the context runs, at once if it already does), `suspendAll()`, `resumeAll()`.
- `setMusicVolume(fraction)`, `setEffectsVolume(fraction)`: 0..1, squared to follow hearing.

## Samples and effects

- `new SoundSampleLoader(soundEngine)` lives apart from the global `loader`, so `loader.reset()` keeps the samples. `loadFromData(code, {rate, samples})` takes mono PCM (`Float32Array`, -1..1), builds the buffer at once and returns the id (the existing one for a known code); `get(id)` gives the `SoundSample` (`getBuffer()`, `getDuration()`).
- `SoundSynth.tone(params)` builds a struck tone in that format: `frequency`, `durationMs`, `decayMs`, optional `gain` (output peak, 1), `attackMs` (2), `rate` (44100), `pitchDrop` (end frequency factor, 1 = none), `harmonics` `[{ratio, gain, decayMul}]` (`decayMul` 1 by default; one partial `{ratio: 1, gain: 1}` without it).
- `new SoundEffectPlayer(soundEngine, bus = null)` plays on the effects bus or the given one, 64 channels at most (`setMaxChannels(count)`).
- `play(sample, options)` returns `{setGain, setPan, stop, isPlaying}`, or null when refused. Options: `gain`, `pan`, `pitch`, `loop`, `ui`, `key`, `origin` `[x, y, z]`, `limit` / `limitRange`, `singular`, `replaceKey`.
- Start rules: a `replaceKey` stops the sound playing on it, `ui` or not; `singular` refuses a second copy of its `key` and `limit` caps the copies of a `key` within `limitRange` (a `singular` start ignores `limit`; both rules apply only to a sound with a `key` and are skipped for `ui` sounds); at the channel cap the quietest positional non-ui channel is dropped, and with none a non-ui start is refused.
- `setPaused(bool)` freezes the non-ui channels where they are and refuses new non-ui starts; `stopAll(uiToo = true)`.

```javascript
const sound   = new SoundEngine().installUnlockListeners().setEffectsVolume(0.8);
const samples = new SoundSampleLoader(sound);
const id      = samples.loadFromData('beep', SoundSynth.tone({frequency: 880, durationMs: 300, decayMs: 80}));
const effects = new SoundEffectPlayer(sound);
const handle  = effects.play(samples.get(id), {gain: 0.7, pan: -0.3, key: 'beep', singular: true});
```

## Music

- `new SoundTrackLoader()`: `loadFromData(code, {format, bytes})` keeps raw song bytes (`ArrayBuffer`); the `SoundTrack` gives `getFormat()`, `getBytes()`.
- `new SoundMusicPlayer(soundEngine)`: `setSynth(synth)`, `setBank(bytes)`, `play(track, loop = true)`, `stop()`. A track starts once there is a synth, a bank, a running context and an open gate; asked earlier, it starts by itself later. The same track asked again keeps playing; a leaving one fades out over 500 ms. `setVolumeGate(fraction)` at 0 stops the track but remembers it (the loudness itself is the music bus).
- A synth implements `SoundMusicSynth`: `init(context, destination)`, `isReady()`, `loadBank(bytes)`, `loadTrack(bytes)`, `play(loop)`, `stop()`. `SoundMusicSynthAdlMidi(processorUrl, wasmUrl)` is the shipped one, over the libADLMIDI-JS wrapper (global `AdlMidi`, loaded by the page).

## Files

| File | Role |
|---|---|
| `website/js/engine/sound/soundEngine.js` | AudioContext, unlock, music and effects buses |
| `website/js/engine/sound/soundSampleLoader.js` | Registry of in-memory samples |
| `website/js/engine/sound/soundSample.js` | One PCM sample as an AudioBuffer |
| `website/js/engine/sound/soundSynth.js` | Tone synthesis |
| `website/js/engine/sound/soundEffectPlayer.js` | Effect channels and start rules |
| `website/js/engine/sound/soundTrackLoader.js` | Registry of songs |
| `website/js/engine/sound/soundTrack.js` | Song bytes and format tag |
| `website/js/engine/sound/soundMusicPlayer.js` | One track at a time over a synth |
| `website/js/engine/sound/soundMusicSynth.js` | Synth contract |
| `website/js/engine/sound/soundMusicSynthAdlMidi.js` | libADLMIDI adapter |
