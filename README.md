# DIALHUG-releases

DIALHUG (anciennement DIALOMG) : channel strip dédié au dialogue (réduction de bruit, EQ dynamique, dynamique), en application autonome et en plug-in AU, VST3, CLAP et AAX.

## Télécharger

**Dernière version : [0.2.1](https://github.com/julessourzac-gif/DIALHUG-releases/releases/tag/v0.2.1)** — [DIALHUG-0.2.1-macOS.dmg](https://github.com/julessourzac-gif/DIALHUG-releases/releases/download/v0.2.1/DIALHUG-0.2.1-macOS.dmg)

macOS 11 ou plus récent, Apple Silicon. Signé et notarisé par Apple ; AAX signé PACE.

SHA-256 du DMG : `202595ede36653031e0aa16479f746f78ec7e96d75c4d088862e7a2c2e7ad391`

Les versions 0.1.x ont été publiées avant le changement de nom : le fichier, l'application et les plug-ins qu'elles installent s'appellent encore DIALOMG. L'installateur retire ces anciens plug-ins.

## Installer

1. Ouvrez le DMG et glissez DIALHUG.app dans Applications.
2. Double-cliquez sur « DIALHUG Installer » : il copie les plug-ins AU, VST3 et CLAP dans `~/Library/Audio/Plug-Ins` et, si Pro Tools est installé, l'AAX dans `/Library/Application Support/Avid/Audio/Plug-Ins` (mot de passe administrateur demandé).
3. Relancez votre DAW.

## Aperçu

Écran principal : ce que chaque module retire ou déplace, de l'entrée à la sortie.

![Écran principal](screenshots/main.png)

| Noise | Tone | Dynamics |
|---|---|---|
| ![Réduction de bruit](screenshots/noise.png) | ![EQ dynamique](screenshots/tone.png) | ![Dynamique](screenshots/dynamics.png) |

## Versions

### 0.2.1 — 10 décembre 2026

- Installateur : « DIALHUG Installer » remplace le script « Installer les plug-ins.command ». Il installe les plug-ins dans les dossiers de macOS, en français ou en anglais, et ne demande le mot de passe que pour l'AAX.

### 0.2.0 — 10 décembre 2026

- Nouveau nom : DIALHUG. Les sessions enregistrées avec DIALOMG se rouvrent.
- Détection de mise à jour : quand une version plus récente est publiée ici, un bouton « Update » apparaît dans l'en-tête (ouvrir la page de téléchargement, ignorer cette version, ou ne plus vérifier). Rien n'est téléchargé ni installé automatiquement.

### 0.1.1 — 10 décembre 2026

- EQ dynamique : la détection de parole fonctionne maintenant sur les prises à bas niveau (jusqu'à −85 dBFS au lieu de −60) ; l'EQ ne reste plus figé sur les prises brutes.
- EQ dynamique : seuils du corps, de la présence et des sifflantes recentrés ; à réglage égal, l'EQ agit sur une prise ordinaire et plus seulement sur les cas extrêmes.

### 0.1.0 — 10 décembre 2026

- Première version. [Télécharger](https://github.com/julessourzac-gif/DIALHUG-releases/releases/tag/v0.1.0)
