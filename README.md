# fingerprint-chromium-arm-mac

macOS arm64 build of ungoogled-chromium (158.0.8127.88) with fingerprint-spoofing patches, based on
[adryfish/fingerprint-chromium](https://github.com/adryfish/fingerprint-chromium).

Each release carries the patches, build arguments and licence notices in `source-<version>.tar.gz`.

## Install

Download the dmg from [Releases](../../releases), open it, and drag `Chromium.app` to `/Applications`.

The dmg is ad-hoc signed (no Apple Developer ID) — macOS will show an "unidentified developer" warning on first
launch. Right-click the app and choose **Open** to bypass it.

## Fingerprint switches

Two kinds of flag work together:

- **`--fingerprint=<seed>`** — drives the canvas/audio noise pattern. This is what makes two personas produce different canvas signatures and WebGL
  hashes even with the same reported hardware.
- **Explicit override flags** — `--fingerprint-gpu-model`, `--fingerprint-hardware-concurrency`, `--fingerprint-device-memory`,
  `--fingerprint-platform-version`, `--fingerprint-platform`, `--fingerprint-brand` — hard-override what the browser reports for those fields,
  regardless of the real hardware underneath. Pass the seed *and* the override flags together; the seed alone doesn't change reported hardware.

`--disable-spoofing=canvas` or `--disable-spoofing=audio` disables the corresponding noise for debugging.

## Personas

5 personas, all real MacBook configurations.

### neo — MacBook Neo (A18 Pro, 6-core CPU, 8GB)
```sh
/Applications/Chromium.app/Contents/MacOS/Chromium \
  --fingerprint=2101 \
  --fingerprint-platform=macos --fingerprint-brand=Chrome \
  --fingerprint-gpu-model="A18 Pro" \
  --fingerprint-hardware-concurrency=6 \
  --fingerprint-platform-version=26.6.2 \
  --fingerprint-device-memory=8
```

### air4 — MacBook Air (M4, 10-core CPU, 16GB)
```sh
/Applications/Chromium.app/Contents/MacOS/Chromium \
  --fingerprint=2204 \
  --fingerprint-platform=macos --fingerprint-brand=Chrome \
  --fingerprint-gpu-model="M4" \
  --fingerprint-hardware-concurrency=10 \
  --fingerprint-platform-version=26.6.2 \
  --fingerprint-device-memory=16
```

### air — MacBook Air (M5, 10-core CPU, 16GB)
```sh
/Applications/Chromium.app/Contents/MacOS/Chromium \
  --fingerprint=2202 \
  --fingerprint-platform=macos --fingerprint-brand=Chrome \
  --fingerprint-gpu-model="M5" \
  --fingerprint-hardware-concurrency=10 \
  --fingerprint-platform-version=26.6.2 \
  --fingerprint-device-memory=16
```

### pro4 — MacBook Pro 14" (M4, 10-core CPU, 16GB)
```sh
/Applications/Chromium.app/Contents/MacOS/Chromium \
  --fingerprint=2304 \
  --fingerprint-platform=macos --fingerprint-brand=Chrome \
  --fingerprint-gpu-model="M4" \
  --fingerprint-hardware-concurrency=10 \
  --fingerprint-platform-version=26.6.1 \
  --fingerprint-device-memory=16
```

### pro — MacBook Pro 14" (M5, 10-core CPU, 16GB)
```sh
/Applications/Chromium.app/Contents/MacOS/Chromium \
  --fingerprint=2303 \
  --fingerprint-platform=macos --fingerprint-brand=Chrome \
  --fingerprint-gpu-model="M5" \
  --fingerprint-hardware-concurrency=10 \
  --fingerprint-platform-version=26.6.1 \
  --fingerprint-device-memory=16
```

`air4`/`air` and `pro4`/`pro` intentionally share every field except the GPU model string and noise seed — real base M4 and M5 Air/Pro chips both
have a 10-core CPU at the 16GB tier, so that's what two real Macs of different chip generations would actually look like.
