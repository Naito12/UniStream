# UniStream

**UniStream** est une application multimédia unifiée (**Windows Desktop**, **Android Mobile/Tablette** et **Android TV**) qui rassemble vos serveurs **Plex**, **Jellyfin**, **Kavita**, **Suwayomi**, **Radarr**, **Sonarr** et **OPDS** au sein d'une interface moderne personnalisable, avec synchronisation automatique via **Google Drive**.

> **Télécharger la dernière version (`v1.0.0`) :** [Accéder aux Releases GitHub](https://github.com/Naito12/UniStream/releases/latest)
>
> - **Windows (Installeur)** : [`UniStream-v1.0.0-Windows-Setup.exe`](https://github.com/Naito12/UniStream/releases/download/v1.0.0/UniStream-v1.0.0-Windows-Setup.exe)
> - **Windows (Portable)** : [`UniStream-v1.0.0-Windows-Portable.zip`](https://github.com/Naito12/UniStream/releases/download/v1.0.0/UniStream-v1.0.0-Windows-Portable.zip)
> - **Android Mobile, Tablette & Android TV** : [`UniStream-v1.0.0-Android.apk`](https://github.com/Naito12/UniStream/releases/download/v1.0.0/UniStream-v1.0.0-Android.apk)

---

## Versions & Plateformes (`v1.0.0`)

| Plateforme | Version | Technologie | Prérequis | Points forts |
| :--- | :---: | :--- | :--- | :--- |
| **Windows Desktop** | `1.0.0` | Kotlin • Compose Desktop (JVM 17) | Windows 10 / 11 (64 bits) | Lecteur vidéo FFmpeg/JavaCV, lecteur manga, raccourcis clavier & souris personnalisables, synchronisation Google Drive |
| **Android Mobile & Tablette** | `1.0.0` | Kotlin • Jetpack Compose Material 3 | Android 8.0+ (API 26+) | Lecteur Media3/ExoPlayer, gestes tactiles, lecteur manga (Manga, Classique, Webtoon, Double Page), hors-ligne, OPDS, synchro Google Drive |
| **Android TV / Google TV** | `1.0.0` | Kotlin • Compose for TV | Android TV 8.0+ (API 26+) | Inclus dans l'application Android, navigation télécommande D-Pad, lecteur vidéo ExoPlayer & lecteur manga Double Page |

---

## Fonctionnalités principales

### Univers & Sagas unifiés
- Regroupement automatique par franchise/collection (et organisation manuelle personnalisée) réunissant sur une seule page toutes les séries (saisons & épisodes), films/OAV (**Plex** et/ou **Jellyfin**, utilisables seuls ou fusionnés simultanément) et mangas/chapitres (**Kavita**).
- Épinglage d'univers favoris, personnalisation des titres/résumés et masquage des éléments indésirables.

### Synchronisation Google Drive automatique
- Connexion en un clic au compte Google (assistant guidé au premier lancement).
- Synchronisation automatique et transparente des univers personnalisés et règles entre vos appareils **Windows** et **Android** via le dossier privé d'application Google Drive (`drive.appdata`).
- Accès rapide au compte Google (avatar, synchronisation manuelle, changement de compte) directement depuis la barre supérieure.

### Lecture Vidéo & Manga dédiée
- **Vidéo (Plex & Jellyfin)** : Direct Play et transcodage HLS, sélection des pistes audio et sous-titres, vitesse de lecture, format d'image, saut d'intro/générique, reprise et synchronisation de la progression (connexion à **Plex**, **Jellyfin**, ou **les deux en même temps** avec bibliothèques fusionnées).
- **Manga / Scans (Kavita & OPDS)** : 4 modes de lecture (**Manga D→G**, **Classique G→D**, **Webtoon**, **Double Page**), zoom, thèmes de fond (Noir OLED, Gris sombre, Sépia), préchargement des pages et synchronisation de lecture.

### Recherche & Acquisition intégrées
- Intégration de **Radarr** (films), **Sonarr** (séries) et **Suwayomi** (mangas) pour rechercher et gérer vos contenus sans quitter l'application.
- Support des catalogues **OPDS** (Komga, Calibre-Web, BD) sur Android.

### Interface « Cinema Glass » personnalisable
- Thèmes d'accentuation, Hero Spotlight, taille des jaquettes, réorganisation/masquage des rangées d'accueil et raccourcis clavier/souris sur Windows.

---

## Architecture du projet

- **`:core`** — Modèles partagés, clients API (Plex, Jellyfin, Kavita, Radarr, Sonarr, Suwayomi) et moteur de synchronisation Google Drive.
- **`:desktop`** — Application Windows Desktop (Compose Multiplatform + FFmpeg/JavaCV).
- **`:app`** — Application Android Mobile, Tablette et Android TV (Jetpack Compose + Media3/ExoPlayer + Room/DataStore).

---

## Confidentialité

UniStream accède uniquement à votre adresse e-mail Google (`userinfo.email`) et au dossier caché d'application Google Drive (`drive.appdata`) afin de synchroniser vos propres données entre vos appareils. Aucune donnée n'est partagée avec des tiers.

Consultez la politique complète ici : **[Politique de confidentialité (`PRIVACY.md`)](PRIVACY.md)**
