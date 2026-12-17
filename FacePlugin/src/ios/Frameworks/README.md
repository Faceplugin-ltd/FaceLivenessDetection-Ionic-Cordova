# Engine frameworks

This Cordova plugin launches the **native** liveness screens, so it links the same engine the native iOS
app embeds. One bundle belongs here and it is not in git:

| Bundle | What it is |
| ------ | ---------- |
| `facerecognitionsdk.xcframework` | The engine |

Get it from the
[FaceRecognition-LivenessDetection-iOS release](https://github.com/Faceplugin-ltd/FaceRecognition-LivenessDetection-iOS/releases/tag/latest)
(`runtime.zip`).

The plugin's `hooks/ios_prepare.js` fails if it is absent, so a
missing engine is reported before the build rather than as a link error.
