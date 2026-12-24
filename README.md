# Camera Battle (v0.1, first build)

## Run the server (Node 18+)
    cd server && node server.js
Both phones and the computer on the same Wi-Fi; in the app use http://COMPUTER_IP:8080.
For internet play, host it behind HTTPS (hosting may cost money).

## Get the APK
Push this folder (including .github) to a GitHub repository, open Actions > Build APK,
download the artifact and install app-debug.apk. Or open in Android Studio > Build APK.
Free-tier limits of GitHub Actions apply.

## Test on two phones
1. Register two accounts. 2. Create a room on A, join by ID on B.
3. Both Ready, A starts. 4. Touch the screen to move the crosshair onto the purple drone
(it stands for your opponent), press FIRE. 5. Check HP on both, winner screen, rematch.
6. Claim the daily reward and buy a health upgrade.

## Done (server tested locally; Android code NOT compiled or run)
Register/login, saved profile, rooms, ready/start/share/leave, local rear camera, HUD,
server-side damage/ammo/fire rate/HP, 2-minute timer, weapon store, health upgrades,
daily reward, 10-coin win reward, Arabic/English, weapon sound mute.

## Incomplete
Weapon images (colour dots only), per-weapon particle effects, original sounds (system tones),
reload/selection sounds, music and separate volume controls, rewarded ads and coin purchases
(paid/third-party services need your approval), quality settings, HTTPS, password reset,
email verification, proper database.
Voice chat: not implemented.
Known limits: aim comes from the phone, so a modified app could aim-bot; win rewards could be
farmed with two accounts; rooms are lost when the server restarts.
