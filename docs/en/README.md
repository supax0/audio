<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# audio

**Playing, recording and processing sound with Arabic and English names**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

The package holds the official source of miniaudio, unmodified, and SultanC compiles it with the program, so neither the library nor a C compiler has to be installed. Every name of its modules has an Arabic name next to its original one. The only functions the package adds reserve the memory of the library's objects, whose sizes only the C files know.

## Features

- miniaudio 0.11.26
- Playback and recording through the audio system the machine has, with no library to link when building
- Reading WAV, FLAC and MP3, and writing WAV
- Mixing sounds, spatial sound, filters and effects
- Converting sample formats, channels and sample rates
- 1050 names, each in its own spelling and in Arabic

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add audio
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `audio.engine` | `صوت.محرك_صوت` | Playing files and mixing sounds through one device |
| `audio.sound` | `صوت.أصوات` | One sound and groups of sounds: level, pitch, fades, start and stop times |
| `audio.device` | `صوت.أجهزة` | Playback and recording devices of the system |
| `audio.decoder` | `صوت.فك_ترميز` | Reading WAV, FLAC and MP3 |
| `audio.encoder` | `صوت.ترميز` | Writing WAV |
| `audio.data_source` | `صوت.مصدر_بيانات` | What sound is read from, sources of the program itself included |
| `audio.resource` | `صوت.موارد` | Loading each file once, in the background when asked |
| `audio.buffer` | `صوت.مخازن` | Sound in memory, and ring buffers between two threads |
| `audio.generation` | `صوت.توليد` | Waveforms and noise |
| `audio.filter` | `صوت.مرشحات` | Low-pass, high-pass, band-pass, notch, peak and shelf filters |
| `audio.effect` | `صوت.مؤثرات` | Delay, gain, panning and fading |
| `audio.spatial` | `صوت.صوت_مكاني` | Sound with a place around a listener |
| `audio.node` | `صوت.عقد` | The graph of sources, effects and mixers |
| `audio.conversion` | `صوت.تحويل` | Sample formats, channels and sample rates |
| `audio.volume` | `صوت.مستوى` | Levels in decibels, mixing and silence |
| `audio.file_system` | `صوت.نظام_ملفات` | Where the library reads and writes its files |
| `audio.error` | `صوت.أخطاء` | Results of the functions |
| `audio.configuration` | `صوت.إعداد` | The version, memory and log of the library |
| `audio.source` | `صوت.مصدر` | The C files themselves; the other modules take their names from it |

## Notes

- Supported systems: Linux and macOS, on x86-64 and ARM64.
- Building needs the system's C headers: the `libc6-dev` package or its equivalent on Linux, the Xcode command line tools on macOS.
- The functions are the C functions themselves: they are called inside `unsafe` where needed and follow the ownership, error and threading rules of [miniaudio's documentation](https://miniaud.io/docs/manual/index.html).
- Each object is reserved with its `…_allocate` function, initialized where it stands and not moved after that; `ma_free` gives its memory back.
- The library's internal tools have no Arabic names: locks, jobs and notifications, and the functions that take wide-character paths or memory reserved beforehand.

## Dependencies

Installed automatically: [c_vectors](https://github.com/supax0/c_vectors)

## License

[MIT](../../LICENSE) for the package. miniaudio is public domain or under the MIT-0 license, as its user chooses; the text is in [src/miniaudio/LICENSE](../../src/miniaudio/LICENSE).
