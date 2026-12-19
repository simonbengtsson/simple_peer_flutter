## 1.1.1

- Fix remote description not being awaited before answering or posting ice candidates
- Queue remote ice candidates received before the offer or answer and add them once the remote description is set, since signaling channels don't always keep message order
- Handle platforms (e.g. Windows) that throw instead of returning null when a session description is not set yet

## 1.1.0

- Upgrade flutter-webrtc to 1.8
- Require Dart 3.9 / Flutter 3.35
- `sendText` now returns a `Future` that completes when the message is sent

## 1.0.0

- Upgrade flutter-webrtc to 0.11. No breaking changes known, but marking library as stable.

## 0.1.0

- Upgrade flutter-webrtc to 0.10

## 0.0.14

- Minor dependency updates

## 0.0.13

- Dart 3 and other code improvements

## 0.0.12

## 0.0.11

## 0.0.10

- Use signal info class instead of string
- Add verbose option
- Add webrtc config option
- Add data channel config option
- Improved documentation

## 0.0.9

## 0.0.8

## 0.0.7

## 0.0.6

## 0.0.5

## 0.0.4

- Internal

## 0.0.3

- Internal

## 0.0.2

- Internal

## 0.0.1

- Support data channels
