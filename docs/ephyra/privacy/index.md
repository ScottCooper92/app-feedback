---
layout: default
title: "Privacy policy - Ephyra for Jellyfin"
permalink: /ephyra/privacy/
---
# Privacy policy

*Last updated 2026-12-20. [Change history](https://github.com/ScottCooper92/app-feedback/commits/main/docs/ephyra/privacy/index.md).*

*Ephyra* ("the app") is an app for a Jellyfin server that you run or use. You can watch your library in it and manage the server with it. This policy describes what the app stores, where it sends it, and what it does not do.

## What the app stores on your device

- **Your server's address, its name and version, and your user name and id**, as the server reported them, stored in the clear in the app's private storage.
- **The access token** Jellyfin issued when you signed in. It is encrypted with a key held in the Android Keystore, so the key material never leaves the device's secure hardware, and it is stored on the device.
- **A random identifier for this install**, which the app sends to your server as its device id, so the install appears once in the server's devices list. It survives signing out, because it is this install's identity to every server.
- **An index of the movies and series in your library** (their TMDB ids), held in memory only, so the app can tell Binge what you have. It is dropped when you sign out and when the app is closed.
- **The last values of the remote on/off settings** (see Firebase Remote Config below).
- **What you searched for.** The Search tab of your library keeps the words you searched for, so it can offer them again, on the device and for the server you are signed in to. The search field in the settings keeps the last few pages and settings you opened from it.
- **Your agreement to use plain `http://`**, if you gave it: the address of the server you agreed to reach that way, kept while you are signed in to it.
- **A Quick Connect code you are waiting on**, only until you approve it, it expires or you cancel: it is sealed under the same Keystore key as the access token.
- **Your choices in the app**, on the device: whether the app shows and plays your library (Browse and play), the top quality for Wi-Fi and for mobile data, which of the player's touch gestures are on, the subtitle size and position, whether the app uses the device's font, and whether the app offers to report a problem after a screenshot. An administrator who turns on notifications also has the switch and how often to check, and where the last check got to stored until you sign out (see background activity below).
- **Your answers about usage data and crash reports**: whether you agreed to share usage data (it is off until you do), and whether crash reports are on (they are off until you agree; the first-run question covers both, and you can change each on its own).
- **Three numbers for the rating prompt**: when you first opened the app, how many sign-in codes you approved and scheduled tasks you ran, and when you were last asked to rate the app. They never leave the device. When you have used the app for a while, Google Play may offer to let you rate it; Play draws that card and tells the app nothing about what you do with it.
- **Cached pictures** fetched from your server (user pictures, and the posters, backdrops and still images of the titles you browse), kept in the app's cache so they are not fetched again each time, and **the last log you shared** (redacted), also in the app's cache. Android can clear the cache itself when it needs the space.
- **On an Android TV, the launcher's rows.** The app puts the titles you are partway through, the next episode of what you are watching and what is new in your libraries on the home screen (the system's Play Next row and an Ephyra channel). For each it hands the Android TV system the title, its year or episode, a picture address on your own server and an intent that opens the title here, which holds your server's address and the title's id and never the access token. The system, not the app, keeps them, and the launcher can show them. The app writes nothing when it is not on a television, when the client is off, on the demo, or for a server whose pictures need the token in their address. It remembers, in its private storage, which titles you took off the row so they stay off until you play them again. Signing out empties both rows.
- **The libraries' own small files.** The Firebase and PostHog libraries keep their own identifier for this install and any report or event not yet sent, in the app's private storage, and Android's background work scheduler keeps its own record of the notification check.

The app sets `allowBackup="false"` and excludes everything from cloud backup and device transfer, so Android's own backup does not copy any of the above. Uninstalling the app removes it. Signing out inside the app (or a server refusing your sign-in, or signing in to a different server or as a different user) removes the session and everything the app kept about that account: the saved server and its login, your agreement to use plain `http://`, the index, the cached pictures (the user pictures and the posters, backdrops and still images the app drew), what you searched for in the Search tab, the recent entries of the settings search, the last log you shared, where the notification check got to and what the launcher's rows hold on an Android TV. It does not touch what belongs to the install rather than the account: the random install identifier, the last values of the remote settings, your answers about usage data and crash reports, your choices in the app, the notification switch with its interval, the three rating-prompt numbers, and the libraries' own small files. A picture that was still loading at the moment you signed out can be saved to the cache just after, and stays until Android or the image library clears it. All of it stays until you clear the app's storage or uninstall it.

## Where the app sends data

- **To the server you entered**, for everything the app shows and every change you make, signed in as you. Video, audio and subtitles are streamed from it when you play, and so are the pictures of your library. While you play, the app reports to the same server what you are watching and how far you have got (that you started, your position as you go, when you pause, resume or stop, and that you finished), so your server can keep watch marks and resume points, as any Jellyfin app does. Your server shows these plays in its own activity and session lists as you. If you enter a plain `http://` address, that traffic is unencrypted on the network; use `https://` where you can.
- **To Binge**, on the same device, when Binge is installed: which titles are in your library, playback and watch state, over an Android service binding that never leaves the device. For playback, Binge gets an address on your server, carrying the access token so its player can stream from that server. The token is not sent anywhere else.
- **To the app you pick**, when you share a log: the file goes to whichever app you choose in the share sheet. **To your server**, when you pick an image: it is uploaded as a profile picture or splash screen.
- **To your local network**, in the server step: the app broadcasts a discovery query and lists the servers that answer. Nothing is sent to a server until you pick it.
- **To Google (Firebase Remote Config)**, when the app starts: the app asks for a few on/off values: whether to mention Binge in the app's text, whether the app may ask Google Play to show its rating card, and whether to show and play your library. Firebase's SDK sends a random Firebase installation id and the usual device and app details (app id, version, Android version and locale) with the request. Nothing from your server or account is sent. A build without the Firebase configuration file makes no request at all.

- **To PostHog**, only if you agree to share usage data when the app first asks, or later under This app in your settings. It sends the name of each screen you open (the server step, sign-in, the home, which tab of the library is open (home, favourites or search), the library grid, the player, which kind of title page is open (film, series, season, episode, collection, person or cast and crew), or which console page, such as Libraries or Scheduled tasks), but never which library, title, person, task or user is open inside it, and three events: a sign-in (by password, by Quick Connect, or into the built-in demo, with the kind of server, which is Jellyfin), a failed sign-in with its category (wrong credentials, server unreachable, Quick Connect off or expired, and so on), and signing out. It does not report what you watch or how long. The names are the app's own fixed ones, never an id, a title, an address, a user name or anyone's name, plus PostHog's own app events (installed, updated, opened, backgrounded). Nothing is sent until you agree, and turning it off stops it. PostHog records it against a random identifier for this install, not against you, and derives a rough location from the IP address.
- **To Google (Firebase Crashlytics)**, when the app crashes: what the app was doing, the device model and Android version. This is off until you agree on the first-run screen, and you can turn it off under This app. No user identifier is set, and the app does not forward its logs. The app's own code never puts your server's address or your access token in an exception message, but a crash report carries the message the system wrote for the crash, and for a failed network call that message can name the host. If that matters to you, leave crash reports off. A debug build never sends one.
- **To Google (Play Billing)**, in a release build: when you choose to leave a tip, it is bought and consumed through Google Play under your Google account, and Google takes the payment. Each time the app starts it also asks Google Play whether a tip you paid for has not yet been consumed, and consumes it, because Google refunds a tip that is not acknowledged within three days. That check sends nothing from your server or account. The app keeps no payment or purchase data and sends none anywhere else. The row appears only where Google Play can sell it.
- **To GitHub**, only when you choose Report a bug: the app opens a new issue form in your browser (or shows a code your phone scans, on a television) with the app version, the device and Android version, and the release of your Jellyfin server (for example, "Jellyfin 10.10.7") when the app knows it, filled in. Your server's address and your name are never included, and nothing is sent until you submit the form yourself. The issue is public, in the app-feedback repository.

The app has no server of its own.

## What the app does not do

- No advertising or tracking libraries, and no analytics beyond the screen names and action categories above.
- No account with the app's author, and no sign-in other than to your own server.
- No access to contacts, location, files beyond the photos you pick, the camera, the microphone or the clipboard beyond the copy actions you press.
- No background activity beyond four things: answering Binge when it asks; the check for new activity that an administrator can turn on under This app, Notifications, which is off until they do (the app asks your server now and then, as that administrator, for new sign-in failures, lockouts and warnings in its activity log, and shows a notification with counts; the notification never carries the access token, the server's address, a user name or a log entry's text); on an Android TV, the refresh of the launcher's rows described above, every few hours while the network is up; and, only while a title is playing, the reports to your server described above.
- No downloads of video to the device, and no casting to another device.

## Permissions

- **Internet**, to reach your server.
- **Network state**, to find the device's Wi-Fi and Ethernet networks and send the discovery broadcast on them.
- **Notifications**, only if an administrator turns on the notifications above. It is asked for then.
- **Write to the Android TV home screen** (`WRITE_EPG_DATA`), used only on an Android TV, for the launcher's rows described above.
- **Run at start-up, foreground service and keep awake** (`RECEIVE_BOOT_COMPLETED`, `FOREGROUND_SERVICE`, `WAKE_LOCK`), added by the libraries the app uses (Android's background work scheduler and its video player). They let the notification check be scheduled again after a restart and let a video keep playing with the screen dimmed. The app starts no service of its own that plays in the background.
- **Screen capture detection** (`DETECT_SCREEN_CAPTURE`), on Android 14 and later: the app is told that a screenshot of it was taken, so it can offer to report a problem. It does not see the screenshot. It can be turned off under This app.
- **Local network**, on Android versions that ask for it, so the app can find a Jellyfin server on your home network.

- **Billing** (`com.android.vending.BILLING`), declared by the Google Play Billing library: it lets the app offer a tip through Google Play. Nothing is bought unless you confirm it in Google's own purchase screen.

Libraries the app includes add more to the installed app's manifest; none is used to reach anything beyond what this policy describes.

## Children

The app is for running and watching your own Jellyfin server, and is not directed at children. What it plays is whatever your own server holds.

## Changes

This policy changes when the app's behaviour changes, and its history is this page's change history (linked at the top).

## Contact

Open an issue at https://github.com/ScottCooper92/app-feedback/issues/new/choose and pick the Ephyra form.
