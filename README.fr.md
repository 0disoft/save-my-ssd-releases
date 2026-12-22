# Save My SSD

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-Hans.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md)

Windows x64 · Linux x86-64 | [Dernière version](https://github.com/0disoft/save-my-ssd-releases/releases/latest) · [Code source](https://github.com/0disoft/save-my-ssd) · [GPL-3.0-only](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.txt)

Extension de navigateur qui diagnostique les écritures de stockage des sites web. Sur Chrome, elle peut aussi espacer la sauvegarde automatique des brouillons dans les champs de saisie pris en charge. Firefox prend en charge le diagnostic. Les statistiques peuvent différer du volume réel d’écriture sur le SSD.

## Installation

Fermez Firefox ainsi que toute fenêtre Chrome for Testing ouverte par cet installeur, puis exécutez-le en tant qu’utilisateur standard. Aucune connexion GitHub ni outil de développement n’est requis. Une connexion Internet et de l’espace disque libre sont nécessaires pour télécharger le navigateur.

**Windows** · Exécutez [SaveMySSD-Setup.exe](https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/SaveMySSD-Setup.exe) ou la commande ci-dessous dans PowerShell. L’installeur EXE n’est pas signé par un certificat de signature de code Windows.

```powershell
$f=Join-Path $env:TEMP ("sms-"+[guid]::NewGuid()+".exe"); Invoke-WebRequest -UseBasicParsing https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/SaveMySSD-Setup.exe -OutFile $f -ErrorAction Stop; & $f
```

**Linux** · Pour les bureaux x86-64 disposant d’une session utilisateur systemd. Utilise les bibliothèques de bureau standard ainsi que `tar` et `xz`. Sur Ubuntu, les bibliothèques NSS, NSPR et ALSA manquantes peuvent être téléchargées via APT dans un dossier utilisateur.

```sh
f=$(mktemp) && curl -fL https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/save-my-ssd-linux-amd64 -o "$f" && chmod +x "$f" && "$f"
```

- **Mode par défaut** : Active le mode développeur et charge l’extension dans un profil dédié de Google Chrome for Testing. Les connexions et réglages de Chrome standard ne sont pas importés. Utilisez ensuite le raccourci **Save My SSD** sur le bureau Windows ou dans le menu d’applications Linux.
- **Chrome standard (`-regular`)** : Ajoutez `-regular` au premier lancement pour installer dans le profil `Default` du Google Chrome déjà installé. La première fois, activez manuellement le mode développeur et sélectionnez le chemin affiché via **Charger l’extension non empaquetée**.
- **Firefox** : Installe le fichier XPI signé par Mozilla. Si un seul profil Firefox par défaut est trouvé, il est réutilisé ; sinon un profil dédié est créé et Firefox est téléchargé depuis Mozilla si nécessaire. Sous Windows, une validation administrateur peut être demandée.
- **Options supplémentaires** : `-isolated` utilise également un profil distinct pour Firefox et `-no-open` n’ouvre pas de fenêtre après l’installation. Autorisez l’accès aux sites et le réglage automatique directement dans la fenêtre de l’extension.

## Mises à jour automatiques

Le Planificateur de tâches Windows ou le minuteur utilisateur systemd sous Linux vérifie les versions publiques toutes les 30 minutes. Chrome for Testing et Firefox mettent à jour l’extension lorsque leurs fenêtres sont fermées ; Chrome standard applique les mises à jour en cours d’exécution. Arrêtez toute tâche créée par un ancien installeur pour éviter les doublons.

| Plateforme | Exécutable installé |
|---|---|
| Windows | `%LOCALAPPDATA%\SaveMySSD\Public\save-my-ssd.exe` |
| Linux | `~/.local/share/save-my-ssd/save-my-ssd` |

Consultez `updates.log` dans le même dossier pour voir les résultats. Utilisez `-update` pour vérifier immédiatement et `-stop` pour supprimer la tâche de mise à jour et les raccourcis sans effacer les navigateurs ni les profils. Pour une installation isolée, ajoutez également `-isolated`.

## Confidentialité et portée du dépôt

Les installeurs et extensions sont téléchargés depuis GitHub, et les navigateurs requis depuis Google et Mozilla. Les réglages et statistiques observées restent stockés sur l’appareil. Ce dépôt sert uniquement à la distribution binaire et ne contient ni le code source original ni les clés de signature.
