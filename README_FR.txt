# Cast DLNA Android

Projet Android Studio natif (Kotlin), cible Android 12+.

## Compilation APK
1. Installer Android Studio (version récente) et Android SDK Platform 35.
2. Ouvrir le dossier `CastDLNA_Android`.
3. Laisser Gradle synchroniser le projet.
4. Menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. APK : `app/build/outputs/apk/debug/app-debug.apk`.

## Fonctions incluses
- Découverte SSDP des renderers DLNA sur le Wi-Fi local.
- Envoi SetAVTransportURI / Play / Pause / Stop.
- Choix d'une vidéo locale avec le sélecteur Android.
- Petit serveur HTTP local pour exposer la vidéo sélectionnée au téléviseur.
- Import M3U simple et ajout d'URL.
- Interface sombre compacte avec boutons colorés.

## Limites de cette première version
- Les liens de pages web (YouTube, etc.) ne sont pas résolus avec yt-dlp.
- Le contrôle du volume, de la position et la conversion FFmpeg ne sont pas encore inclus.
- Certains téléviseurs exigent des métadonnées DLNA ou des formats spécifiques.
- Le serveur HTTP utilise une réponse simple ; les recherches/lectures par plages (Range) pourront nécessiter une adaptation selon le téléviseur.
- Le téléphone et le téléviseur doivent être sur le même réseau Wi-Fi. Autorisez le trafic local et désactivez l'isolation AP du routeur si la découverte échoue.

C'est un projet source prêt à ouvrir et compiler dans Android Studio, pas un APK déjà compilé.
