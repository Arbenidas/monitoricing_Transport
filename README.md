# Transport Monitoring

Flutter dashboard that shows passenger activity on a bus fleet in real time. The interface listens to a Firestore collection and updates the counters, alerts and map as events arrive.

## What it does

- Main dashboard with KPIs, an analytics chart, alerts and a live map.
- Fleet screen and a detail screen for each unit.
- `scripts/edge_camera/motion_detector.py` detects motion with OpenCV and records clips from a camera.
- `scripts/vertex_ai_reid.py` compares two images with Vertex AI embeddings to estimate if they show the same person.

## Stack

Flutter, Provider, Cloud Firestore, `fl_chart`, `flutter_map`, Python and OpenCV.

## Run it

```bash
flutter pub get
flutter run -d chrome
```

The app reads the `live_stream` collection. To use your own Firebase project, run `flutterfire configure`. `lib/services/mock_ai_service.dart` has a mock service for working without Firebase.

## Status

Prototype. The Firebase values in the repository identify the project and are not secrets. Access to the data must be limited with Firestore security rules.
