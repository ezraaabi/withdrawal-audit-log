# Exchange selfie step: audit trail

Logs every decision for the traders to an append-only file, with no images, and can purge by age.

- [Setup](#setup)
- [Questions](#questions)
- [Files](#files)

## Setup

Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync. Plug in an arm64 phone and run the `app` configuration. Identify a few photos, then watch the history fill. *Purge* removes old entries.

## Questions

### What stops someone holding up a photo?

Passive liveness runs on the same capture. It is why the score gate comes before the match in the code.

### Why no images in the log?

You rarely need them to answer what happened, and you really do not want to store them if you can avoid it.

### Does it need internet?

Not for the face check. Recognition and liveness run on the phone through the FaceOnLive SDK. Nothing in this project makes a network call.

### Is this production ready?

Still being filled in. The roadmap below is what I intend to do next.

## Files

- `App.kt`
- `AuditLog.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`

Part of a bigger onboarding flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).
