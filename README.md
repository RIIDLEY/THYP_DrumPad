# DrumPad (cours THYP)

Code source de DrumPad, une application Android de création musicale en Kotlin, déposé dans le cadre du cours THYP.

## Fonctionnalités

- Pad de 9 sons
- Enregistrement et réécoute de ses créations
- Inscription et connexion
- Partage des morceaux, écoute de ceux de la communauté et notation en étoiles

## Technologies

Kotlin, Android SDK, MediaPlayer et MediaRecorder, Volley et OkHttp

## Structure

Dans `app/src/main/java/com/example/drumpad/Activity` :

- `Activity` : accueil, pad, créations
- `Activity_Use_Server` : inscription, communauté, profil
- `API_Upload` : envoi des fichiers audio au serveur

Ce dépôt contient uniquement les sources (`app/src`), sans les fichiers de configuration Gradle.
