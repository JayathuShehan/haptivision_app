# HaptiVision

**An offline navigation assistant for visually impaired users, built with Flutter.**

HaptiVision uses the phone camera to find objects around the user and warns them with **vibration patterns** and **spoken descriptions**. All processing runs on the phone. It needs no internet connection and no extra hardware.

<!-- Add a demo GIF or screenshots here, e.g.:
<p align="center"><img src="docs/demo.gif" width="300" alt="HaptiVision demo"></p>
-->

---

## Features

- **Real-time object detection**: an INT8-quantized YOLOv8 model (TensorFlow Lite, 640×640 input, 80 COCO classes) runs on the live camera feed.
- **On-device scene captions**: BLIP image captioning through ONNX Runtime, using separate encoder and decoder models. If BLIP isn't available, the app builds captions from the YOLO results instead.
- **Haptic alerts by priority**:

  | Pattern | Trigger | Feel |
  |---|---|---|
  | Danger | car, truck, bus, motorcycle, bicycle, train, traffic light, stop sign | fast repeating pulses |
  | Obstacle | person, chair, couch, table, bench, bed and similar | slower rhythmic pulses |
  | Clear | nothing relevant detected | no vibration |
  | Low battery | battery below 20% and not charging | single long pulse |
  | System ready | app finished starting up | three short pulses |

- **Spoken feedback**: text-to-speech reads short descriptions such as *"A car ahead."*, at most once every 3 seconds.
- **Responsive UI**: detection and captioning each run on their own background Dart isolate, so the camera preview never freezes.
- **Visual overlay**: bounding boxes with labels and an animated status indicator, for sighted helpers and debugging.

## How it works

```
Camera frame (YUV420 / BGRA)
        │
        ├──► Detection isolate ── YOLOv8 TFLite ── confidence filter + NMS ──► labels & boxes
        │                                                              │
        │                                                              ├──► Haptic engine (danger / obstacle / clear)
        │                                                              └──► Fallback caption
        │
        └──► Caption isolate ─── BLIP encoder → greedy decoder (ONNX) ──► caption
                                                                       │
                                                                       └──► Text-to-speech (rate-limited)
```

## Project structure

```
lib/
├── main.dart             # App entry, camera stream, UI, TTS and battery monitoring
├── object_detector.dart  # YOLOv8 TFLite inference in a background isolate (pre/post-processing, NMS)
├── blip_local.dart       # On-device BLIP captioning with ONNX Runtime in a background isolate
└── haptic_engine.dart    # Vibration patterns and mapping from object class to alert category
assets/models/
├── best_int8.tflite      # YOLOv8 INT8 model
└── labels.txt            # COCO class labels
```

## Getting started

### Prerequisites

- Flutter SDK (Dart `^3.11.3`)
- A physical Android or iOS device with a camera. Emulators can't test the camera or vibration properly.

### Run

```bash
git clone https://github.com/JayathuShehan/haptivision_app.git
cd haptivision_app
flutter pub get
flutter run
```

Allow camera access when the app asks.

### Optional: enable on-device BLIP captions

The BLIP model files aren't in this repository because they're too large. Without them, the app uses captions built from the YOLO results. To turn on BLIP:

1. Export BLIP (`Salesforce/blip-image-captioning-base`) to ONNX as separate encoder and decoder models, then quantize both to INT8.
2. Put these files in `assets/models/`:
   - `encoder_int8.onnx`
   - `decoder_int8.onnx`
   - `blip_vocab.json` (a map from token ID to token)
3. Rebuild the app.

If your export uses different tensor names, update the constants at the top of `lib/blip_local.dart`.

## Tech stack

Flutter · Dart · TensorFlow Lite (`tflite_flutter`) · YOLOv8 · ONNX Runtime · BLIP · Dart Isolates · `camera` · `flutter_tts` · `vibration` · `battery_plus` · `permission_handler`

## Disclaimer

HaptiVision is a research and portfolio project. It isn't a certified mobility aid and should not replace a white cane, guide dog or other proven assistive tools.

## License

[MIT](LICENSE) © 2026 Jayathu Shehan Dewmina
