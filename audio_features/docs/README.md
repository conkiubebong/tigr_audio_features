# API

All `source` / `target` arguments are addresses of `float32` blocks. Blocks you allocate are yours to
`mem.free`; objects free their own memory in `close()`. Objects are for one thread at a time.
Invalid parameters raise `ValueError`.

- [buffers](#audio_featuresbuffers), [resample](#audio_featuresresample), [fft](#audio_featuresfft),
  [stft](#audio_featuresstft), [mel](#audio_featuresmel), [whisper](#audio_featureswhisper)

## `audio_features.buffers`

```python
alloc_f32(count) -> int
f32_from_list(values) -> int
f32_to_list(block, count) -> list[float]
```

## `audio_features.resample`

```python
Resampler(from_rate, to_rate, quality=HQ)          # FAST, HQ, VHQ
    output_length(count) -> int                    # ceil(count * to_rate / from_rate)
    process(source, count, target) -> int          # whole signal
    push(source, count, target) -> int             # stream: target holds pending(count) values
    flush(target) -> int                           # end of stream; then ready for the next one
    pending(count) -> int
    reset(); close()
resample(samples, from_rate, to_rate, quality=HQ) -> list[float]
```

A streamed signal gives the same samples as `process`. The output has no delay: `push()` holds back
the last `half` input samples until more arrive or `flush()` is called.

## `audio_features.fft`

```python
Fft(n)             # fill `data` with n (re, im) float64 pairs; run() -> address of the result
RealFft(n)         # forward_frame(): `frame` (n float64) -> `spectrum` (n // 2 + 1 pairs)
                   # inverse(): `spectrum` -> `frame`, divided by n
```

A length with a large prime factor p costs about n * p operations.

## `audio_features.stft`

```python
window(kind, length, periodic=True) -> list[float]     # hann, hamming, blackman, rect
Stft(n_fft, hop, win_length=0, kind="hann", center=True, pad_mode="reflect")   # or "constant"
    frames(count) -> int; bins
    complex(source, count, target) -> int          # frames * bins * 2 (re, im)
    power(source, count, target) -> int            # frames * bins
    inverse(spectra, frames, target, count)        # windowed overlap-add
    close()
```

## `audio_features.mel`

```python
MelFilterbank(sample_rate, n_fft, bands, fmin=0.0, fmax=0.0, htk=False, slaney_norm=True)
    weights                       # float32, bands * bins
    apply(power, target, stride=1)
    close()
hz_to_mel(hz, htk=False); mel_to_hz(mel, htk=False)
```

A mel spectrogram of a list of samples:

```python
import mem
from audio_features.buffers import alloc_f32, f32_from_list
from audio_features.stft import Stft
from audio_features.mel import MelFilterbank

stft: Stft = Stft(1024, 256)
bank: MelFilterbank = MelFilterbank(22050, 1024, 80)
source: int = f32_from_list(samples)
frames: int = stft.frames(len(samples))
power: int = alloc_f32(frames * stft.bins)
stft.power(source, len(samples), power)
mel: int = alloc_f32(frames * 80)
for t in range(frames):
    bank.apply(power + t * stft.bins * 4, mel + t * 80 * 4)
```

## `audio_features.whisper`

```python
WhisperLogMel(mels=80)                             # 128 for large-v3
    compute(source, count, target)                 # 16 kHz; mels * 3000 values, band by band
    features(samples, start=0) -> list[float]
    close()
```
