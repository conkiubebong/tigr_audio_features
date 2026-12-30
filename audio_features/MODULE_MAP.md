# Module map

| File | Contents | Imports |
| --- | --- | --- |
| `__init__.tg` | version, list of imports | - |
| `buffers.tg` | float32 blocks <-> lists | `mem` |
| `resample.tg` | `Resampler`, `resample` | `math`, `mem`, buffers |
| `fft.tg` | `Fft`, `RealFft` | `math`, `mem` |
| `stft.tg` | `window`, `Stft` | `math`, `mem`, fft |
| `mel.tg` | `MelFilterbank`, Slaney / HTK scales | `math`, `mem`, buffers |
| `whisper.tg` | `WhisperLogMel` | `math`, `mem`, buffers, mel, stft |

No module dependencies. `tigr_darray` has an FFT over `list[float]`; this module keeps its own
because it works on raw blocks and must not pull in the array library.

The behaviour follows librosa (mel filterbank, STFT framing), transformers' WhisperFeatureExtractor
and soxr's HQ band edges; no code is copied or translated from them (see `LICENSE-UPSTREAM`).

Licence: MIT OR Apache-2.0 (`LICENSE-MIT`, `LICENSE-APACHE`).
