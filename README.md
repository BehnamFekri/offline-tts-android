# Offline Persian TTS for Android

An experimental, single-module Android vertical slice for on-device Persian text-to-speech.

**Current app version:** `0.1.0` (`versionCode 1`)  
**Android target:** `minSdk 26`, `targetSdk 35`, ARM64-v8a only.

## Pipeline

`Persian text → Piper VITS model → sherpa-onnx → app-private WAV → Media3 playback`

Speech generation and playback are designed to work locally after a compatible model has been imported.

## Model Import

Large model files are deliberately excluded from this repository and the APK. Download a converted sherpa-onnx archive, extract it, then import its model folder from the app:

- [Amir medium](https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-fa_IR-amir-medium.tar.bz2)
- [Ganji medium](https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-fa_IR-ganji-medium.tar.bz2)
- [Gyro medium](https://github.com/k2-fsa/sherpa-onnx/releases/download/tts-models/vits-piper-fa_IR-gyro-medium.tar.bz2)

Select the extracted archive root containing the voice ONNX file, `tokens.txt`, and `espeak-ng-data/`. Import copies the selected model into the app's private files directory.

Voice defaults are intentionally not finalized. Compare recordings on target ARM64 devices and obtain Persian speaker feedback before selecting a default.

## Model Source and Licensing

The model archive pages identify these as conversions of the corresponding [Piper Persian voice models](https://huggingface.co/rhasspy/piper-voices/tree/main/fa/fa_IR). Amir and Ganji model cards list Datacula datasets under CC0. Gyro's model card points to its dataset source and says to see that source for licensing, so its terms still need confirmation.

The voice repository is labeled MIT, but retain per-model and dataset attribution/terms. sherpa-onnx's Apache-2.0 license does not grant rights to model datasets. Verify each model and dataset's redistribution terms before republishing model files.

## Build and Tests

Open this directory in Android Studio and build the `app` debug variant. Or, on Windows:

```powershell
.\gradlew.bat assembleDebug
.\gradlew.bat testDebugUnitTest
```

The build targets ARM64-v8a only. These commands are instructions; this README does not claim that a build or device test was run as part of this documentation update.

## Project Status

This repository is a prototype/vertical slice, not a claim of a finalized production app. Model licensing review, device-level voice evaluation and release readiness must be verified separately.
