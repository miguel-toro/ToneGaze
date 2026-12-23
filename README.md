# ToneGaze

**See what you hear.** A free, lightweight native macOS toolkit for guitarists who want to understand, balance and match their tones.

[**Download ToneGaze — latest release**](https://github.com/miguel-toro/ToneGaze/releases/latest)

## Features

- Real-time USB loudness (LUFS) and Room/Amp microphone readings (estimated dBA/dBC until calibrated).
- Adjustable Clean, Drive and Lead loudness targets or target-free monitoring.
- Live spectrum analysis, educational guitar EQ regions and tone-reference overlays.
- Capture a reference from an audio file or Mac application audio, then compare your own guitar tone. Stored listening clips are for reference only.
- Dynamics comparison and educational suggestions; virtual cabinet analysis, custom WAV impulse responses and tuner.
- Adjustable layout, graph labels, reading sizes and dark/light/system appearance.

## Getting started

1. Download the Universal ZIP from Releases (not the automatically generated source-code archives).
2. Unzip it and drag ToneGaze.app into Applications.
3. Open ToneGaze and grant microphone access when prompted. This independent build is ad-hoc signed, not Apple-notarized. macOS may block first launch; only if you trust this download, use System Settings → Privacy & Security → Open Anyway after the initial launch attempt.
4. Connect your audio interface or multieffects unit; choose the USB input and optional Room/Amp microphone, then click Start.
5. Play your guitar and select the USB or Room/Amp card to view its measurements. Use the spectrum and Tone Guide to compare tones.

**Requirements:** macOS 14 Sonoma or later; universal Apple Silicon and Intel binary. Apple Silicon tested by the developer; Intel hardware testing is pending. Native application audio capture requires macOS 14.2 or later; compatibility capture is also available. macOS may require audio or screen recording permission.

## Tone matching tips

Use an isolated guitar passage and play a similar riff with comparable cabinet conditions. Tone Guide compares the normalized spectrum of the performance, not an EQ filter response. Matching curves is a useful starting point, not proof of identical tone. The included tone profiles and cabinet approximations are educational, not measured commercial products. Match by ear too.

## Privacy and support

Analysis and saved reference clips are local. No ads, subscriptions or in-app payment processing. If this app helps you, optional PayPal contributions are available in Settings.

Report bugs and suggestions in [Issues](https://github.com/miguel-toro/ToneGaze/issues). Include your macOS version, Mac model, audio device and steps to reproduce. Avoid uploading private audio or other personal information.

Created by Miguel Toro. Free to use; application source code is not published in this repository.
