# Media-Pulse-App — Release-Kanal

Öffentlicher Verteilungs-Kanal für die **Media-Pulse** Android-TV-App
(Fork von jellyfin-androidtv, privates Quell-Repo).

Jedes Release enthält:
- `AndroidPlexAlternative-debug.apk` — das installierbare APK (über die alte Version drüber installieren)
- `version.json` — Manifest für das In-App-Auto-Update (versionCode + Download-URL + Notizen)

Die App prüft beim Start `releases/latest/download/version.json` und bietet bei einer neueren
Version ein Update an.
