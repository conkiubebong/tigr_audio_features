# tigr_audio_features

Audio features for speech models, written in Tigr with no dependency and no DLL.

- Resampling: Kaiser-windowed sinc polyphase filter, three qualities, one-shot or streaming.
- FFT of any length (mixed radix) and real-signal forward / inverse transforms.
- STFT and ISTFT with the framing of `librosa.stft` / `torch.stft`.
- Mel filterbanks (Slaney or HTK) and Whisper's log-mel input (80 or 128 bands).

Data is passed as `float32` blocks of raw memory (`mem` addresses); list helpers are included.

## Install

```sh
daomai install tigr_audio_features
```

## Quick start

```python
from audio_features.resample import resample
from audio_features.whisper import WhisperLogMel

samples: list[float] = [0.0] * 22050          # one second of audio at 22.05 kHz
speech: list[float] = resample(samples, 22050, 16000)
front: WhisperLogMel = WhisperLogMel()
mel: list[float] = front.features(speech)     # 80 rows of 3000 values
front.close()
print(len(speech), len(mel))                  # 16000 240000
```

See [the API](audio_features/docs/README.md).

## Accuracy

Measured on synthetic signals (`tests/vectors`):

| Part | Reference | Largest difference |
| --- | --- | --- |
| Mel filterbank | librosa 0.11 | 2e-9 |
| STFT | librosa 0.11 | 5e-16 (as float32) |
| Whisper log-mel | transformers 5.22 | 4e-6 |
| Resampler HQ, 8 to 16 kHz and 16 to 44.1 kHz | soxr 1.1 HQ | 1.3e-4 |
| Resampler HQ, 22.05 and 48 kHz to 16 kHz | soxr 1.1 HQ | 4.3e-3 (signal with content above 8 kHz; the transition bands differ) |

## Speed

One thread of a Xeon E5-2686 v4, DaoMai 0.2.69 `--release`, 30 s of audio (`tests/bench.tg`):

| Operation | Time |
| --- | --- |
| Resample 22.05 to 16 kHz, FAST / HQ / VHQ | 32 / 59 / 89 ms |
| Resample 48 to 16 kHz, HQ | 81 ms |
| STFT power, 400 / hop 160 | 114 ms |
| Whisper log-mel | 142 ms |

soxr HQ does the 22.05 kHz case in 13 ms.

## Tests

```
daomai run --mem-stats --path . --path tests tests/test_fft_stft.tg <repo>\tests\vectors
daomai run --mem-stats --path . --path tests tests/test_features.tg <repo>\tests\vectors
daomai run --mem-stats --path . --path tests tests/test_resample.tg <repo>\tests\vectors
```

The tests read files through kernel32, so they run on Windows; the module itself calls only `math` and `mem`.

## Licence

MIT OR Apache-2.0, at your option: [LICENSE-MIT](audio_features/LICENSE-MIT),
[LICENSE-APACHE](audio_features/LICENSE-APACHE). No third-party code is included; see
[LICENSE-UPSTREAM](audio_features/LICENSE-UPSTREAM).
