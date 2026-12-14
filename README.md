# Base Recorder HDR

An independent Android screen-recorder starter project written in Kotlin.

## Current implementation
- Native Android app
- MediaProjection consent flow
- Foreground screen-recording service
- MP4 recording using MediaRecorder
- 720p / 1080p / 1440p / 2160p output-size presets (device-dependent)
- Optional microphone audio
- Stop action in ongoing notification
- Opens the system video gallery

## Important limitations
This is a first working foundation, not a feature-complete clone of the reference application.
- HDR is NOT implemented in this starter. The app name does not mean the output is HDR.
- Internal/system audio, pause/resume, floating overlay, facecam, drawing, video editor, Shizuku/Dhizuku/root integrations, custom FPS/codec/bitrate UI and robust MediaStore export are not implemented yet.
- Recordings are currently written to the app-specific Movies directory: `Android/data/com.baserecorder.hdr/files/Movies/BaseRecorderHDR`.
- Microphone capture depends on Android permission and device policy.
- Some devices reject high output sizes or fail MediaRecorder preparation. The service safely stops on errors.
- Android screen capture restrictions and consent prompts must be respected.

## Build
1. Open this folder in Android Studio.
2. Install JDK 17 and Android SDK 35.
3. Allow Gradle sync.
4. Run the `app` configuration on a real Android device.
5. Grant microphone permission in Android settings if microphone recording is required.

## License
This newly written starter code is provided under the MIT License. The uploaded reference project has its own MIT copyright notice; preserve its original notice if redistributing any of its source files.
