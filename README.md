# AlienIsolationVoiceRestore

**The Alien can hear your voice again. Now, humans and androids can too.**

**L'Alien peut de nouveau entendre votre voix. Désormais, les humains et les androïdes aussi.**

A free, unofficial microphone-reactivity mod for *Alien: Isolation* on Windows, created by **InuraFRA (Inura)**.

[**Download / Télécharger v1.1.0**](https://github.com/InuraFRA/Alien-Isolation-VoiceRestore/releases)

---

## English

### What does it do?

AlienIsolationVoiceRestore detects microphone activity and sends sound-perception events through the game's existing `NPC_FakeSense` system.

Speaking can attract the Alien's attention during gameplay. With v1.1.0, nearby humans and androids can also react to your voice when the corresponding options are enabled.

### What's new in v1.1.0?

- **Native Voice Restore menu:** accessible from Pause and the title screen Options.
- **Microphone selection:** choose your microphone directly in-game.
- **Detection sensitivity:** adjustable from 0.50 to 2.00.
- **Voice transmission indicator:** an optional "VOICE TRANSMITTED" HUD icon, enabled by default and configurable via the INI file.
- **Human and android reactions:** optional, disabled by default.
- **Microphone notifications:** disconnected, unavailable, calibrating, reconnected and ready.
- Improved microphone identification and reconnection handling.
- Safer installation and removal of the in-game settings page.

No Kinect or manual DLL injector is required.

### Installation

1. Download **`AlienIsolationVoiceRestore_v1.1.0.zip`** from GitHub Releases. Do not download the automatically generated source-code archives.
2. Close the game and follow the backup instructions in `README_EN.md`.
3. Locate the game directory containing `AI.exe`.
4. Check for existing mods and loaders. **Never overwrite another mod's `d3d11.dll`.**
5. Copy the nine installation files listed in the included README.
6. Run `VoiceRestore-Menu-Install.cmd` if you wish to install the optional in-game settings page. Use the supplied launchers and Windows PowerShell 5.1.
7. Launch the game normally through Steam or Epic.

If upgrading from v1.0.0, follow the dedicated upgrade instructions before copying any files.

The included `README_EN.md` contains complete installation, recovery, troubleshooting and uninstall instructions.

### Compatibility and limitations

Gameplay validation was performed on specific Windows Steam and Epic Games builds.

| Feature | Steam | Epic |
|---|---|---|
| Alien voice detection | Validated | Validated |
| Voice Restore menu | Validated | Validated |
| Microphone settings | Validated | Validated |
| Transmission indicator | Validated | Validated |
| Human and android reactions | Validated | Validated |

Gameplay features listed above were tested before the final improvements to the menu patcher. The author confirms human and android reactions on both editions; detailed Epic reaction metrics were not recorded in the supplied test reports. The gameplay binaries remain unchanged. The final transactional menu patcher has been validated on isolated copies and real Steam and Epic Games installations, including menu removal, restoration, backup preservation and reinstallation.

Other executable builds, Linux, alternative ASI loaders and combinations with other mods remain unvalidated.

### Privacy

Microphone processing is entirely local.

- No speech recognition.
- No audio recording.
- No microphone audio transmitted over the network.
- No generative AI model running within the mod.

Review diagnostic logs and configuration files before sharing them, as they may contain microphone names.

### Integrity and license

Official v1.1.0 ZIP SHA-256:

`33117ded87ccdb9dd738d4c889379a5c462881403254de933e8d29a6b8405293`

The archive includes `SHA256SUMS.txt`, installation documentation, validation details and licensing terms.

**AIVR is free but not open source.** Distribution and use remain governed by the original `LICENSE_AIVR.txt`.

Ultimate ASI Loader is separately licensed under MIT.

### Credits

- **InuraFRA:** Mod creator, original concept, development direction, reverse engineering, code contribution, testing and in-game validation.
- **OpenAI Codex, ChatGPT & Anthropic Claude:** Substantial development assistance, including software design, code generation, debugging, technical research, testing and documentation.
- **ThirteenAG and Ultimate ASI Loader contributors:** Bundled x86 ASI loader, licensed under MIT.
- **OpenCAGE (Matt Filer) and Ghidra:** Investigation and development tools.

No generative AI model runs within the mod.

This is an unofficial fan mod, not endorsed by SEGA, Creative Assembly or the *Alien* rights holders.

### Special Thanks

**To my brother, Eridwyn** — Even beyond this project, you helped light my way when I was lost in the dark. Thank you for being there when I needed it most.

---

## Français

### Présentation

AlienIsolationVoiceRestore permet à l'Alien de réagir à l'activité sonore captée par votre microphone grâce au système de perception existant du jeu.

Depuis la v1.1.0, les humains et les androïdes à proximité peuvent également réagir à votre voix lorsque les options correspondantes sont activées.

### Nouveautés de la v1.1.0

- **Menu Voice Restore natif**, accessible depuis Pause et Options.
- **Sélection du microphone** directement en jeu.
- **Sensibilité de détection** réglable de 0,50 à 2,00.
- **Indicateur de transmission vocale** activé par défaut et désactivable depuis le fichier INI.
- **Réactions des humains et des androïdes**, désactivées par défaut.
- **Notifications du microphone** : déconnexion, indisponibilité, calibration, reconnexion et disponibilité.
- Amélioration de la gestion et de la reconnexion du microphone.
- Sécurisation de l'installation et du retrait de la page Voice Restore.

Aucun Kinect ni injecteur DLL manuel n'est nécessaire.

### Installation

1. Téléchargez **`AlienIsolationVoiceRestore_v1.1.0.zip`** depuis les Releases GitHub, et non les archives de code source générées automatiquement.
2. Fermez le jeu et effectuez les sauvegardes décrites dans `README_FR.md`.
3. Localisez le dossier contenant `AI.exe`.
4. Vérifiez les éventuels mods et chargeurs existants. **N'écrasez jamais le fichier `d3d11.dll` d'un autre mod.**
5. Copiez les neuf fichiers d'installation indiqués dans le README fourni.
6. Exécutez `VoiceRestore-Menu-Install.cmd` si vous souhaitez installer la page de réglages facultative. Utilisez les lanceurs fournis et Windows PowerShell 5.1.
7. Lancez normalement le jeu via Steam ou Epic.

Pour une mise à jour depuis la v1.0.0, suivez les instructions dédiées avant de copier les fichiers.

Consultez `README_FR.md` pour les instructions complètes d'installation, de récupération, de dépannage et de désinstallation.

### Compatibilité et limites

Les fonctionnalités principales ont été validées en jeu sur les versions Windows Steam et Epic testées.

| Fonctionnalité | Steam | Epic |
|---|---|---|
| Détection vocale de l'Alien | Validé | Validé |
| Menu Voice Restore | Validé | Validé |
| Réglages du microphone | Validé | Validé |
| Indicateur de transmission | Validé | Validé |
| Réactions des humains et des androïdes | Validé | Validé |

Les fonctionnalités ci-dessus ont été testées avant les dernières améliorations du patcheur de menus. L'auteur confirme les réactions des humains et des androïdes sur les deux éditions ; les rapports fournis ne contiennent pas de mesures détaillées équivalentes sur Epic. Les binaires du mod restent inchangés. Le patcheur transactionnel définitif a été validé sur des copies isolées ainsi que sur les installations réelles Steam et Epic Games, notamment pour le retrait, la restauration, la conservation des sauvegardes et la réinstallation du menu.

Les autres versions de l'exécutable, Linux, les chargeurs ASI alternatifs et la coexistence avec d'autres mods restent non validés.

### Confidentialité

Le traitement du microphone est entièrement local.

- Aucune reconnaissance vocale.
- Aucun enregistrement audio.
- Aucune transmission audio sur le réseau.
- Aucun modèle d'intelligence artificielle générative exécuté dans le mod.

Vérifiez les journaux et fichiers de configuration avant de les partager.

### Intégrité et licence

SHA-256 officiel de l'archive v1.1.0 :

`33117ded87ccdb9dd738d4c889379a5c462881403254de933e8d29a6b8405293`

L'archive contient `SHA256SUMS.txt`, les instructions d'installation, les détails de validation et les conditions de licence.

**Voice Restore reste gratuit, mais n'est pas open source.** La licence originale `LICENSE_AIVR.txt` reste inchangée.

Ultimate ASI Loader conserve sa propre licence MIT.

### Crédits

- **InuraFRA :** Créateur du mod, conception originale, direction du développement, rétro-ingénierie, contribution au code, tests et validation en jeu.
- **OpenAI Codex, ChatGPT et Anthropic Claude :** Assistance substantielle au développement, notamment à la conception logicielle, à la génération de code, au débogage, aux recherches techniques, aux tests et à la documentation.
- **ThirteenAG et les contributeurs d'Ultimate ASI Loader :** Chargeur ASI x86 fourni sous licence MIT.
- **OpenCAGE (Matt Filer) et Ghidra :** Outils de recherche et de développement.

Aucun modèle d'intelligence artificielle générative ne s'exécute dans le mod.

Ce mod est non officiel et n'est pas approuvé par SEGA, Creative Assembly ou les ayants droit d'Alien.

### Remerciements

**À mon frère, Eridwyn** — Même au-delà de ce projet, tu as éclairé mon chemin lorsque j'étais perdu dans l'obscurité. Merci d'avoir été là quand j'en avais le plus besoin.

---

**Official downloads / Téléchargements officiels :** [GitHub Releases](https://github.com/InuraFRA/Alien-Isolation-VoiceRestore/releases)

## Support the creator / Soutenir le créateur 💜

If you enjoy my independent creations, you can leave a **completely optional tip** on [Ko-fi — Inura](https://ko-fi.com/inura).

All public releases remain free. Donations do not provide exclusive content, early access or development commitments.

---

Si vous appréciez mes créations indépendantes, vous pouvez me soutenir par un **don entièrement facultatif** sur [Ko-fi — Inura](https://ko-fi.com/inura).

Mes créations publiques restent gratuites, sans contenu exclusif ni contrepartie obligatoire.
