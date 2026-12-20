# AI Music and Editz — Android Studio starter project

## Open
1. Download and unzip `AiMusicAndEditz-AndroidStudio.zip`.
2. In Android Studio choose **Open** and select the unzipped `AiMusicAndEditz` folder.
3. Let Gradle sync. Use JDK 17 and Android SDK 35.
4. Run on an Android device or emulator (Android 8.0+).

## Included now
- Jetpack Compose dark-themed app shell with Home, Music and Edit Studio tabs.
- Android document picker for selecting local audio, photos and videos.
- Media3 ExoPlayer playback for a selected local audio file.
- Starter project input UI for raw media and a reference video.

## Important limitations
This is a runnable starter foundation, not the finished AI product. It does not yet:
- connect to a licensed commercial streaming catalog;
- show live trending/Reels audio charts;
- understand a reference video with AI;
- automatically arrange footage, apply effects, or export a finished edit.

Those features need provider/API credentials, licensing and additional backend/model work. Do not put private API keys in the Android app. Use a backend for secrets. A music provider must explicitly permit playback in your app; metadata/search access does not grant streaming rights.

## Suggested next build stages
1. Add a backend and a licensed music provider (OAuth, catalog search, playback entitlements).
2. Add trend data from permitted chart/social APIs.
3. Upload reference and source media to a secure processing service with user consent.
4. Implement reference analysis and editable timeline generation.
5. Render with Media3 Transformer and provide export/share.
