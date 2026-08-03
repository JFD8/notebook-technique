---
title: Firmware Core One - Compilation sur Mac Apple Silicon
---

# Compiler le firmware Prusa Core One sur Mac Apple Silicon (M1/M2/M3...)

## Objectif

Mettre en place une chaîne de compilation 100% native Apple Silicon (sans Rosetta) pour construire le firmware Prusa-Firmware-Buddy pour l'imprimante Core One, en vue d'y intégrer plus tard des modifications personnalisées (steps/mm pour poulies GT1.5 21T).

---

## Les outils nécessaires

| Outil | Rôle |
|---|---|
| **Homebrew** | Gestionnaire de paquets pour macOS. Sert à installer tous les outils ci-dessous. |
| **Xcode Command Line Tools** | Fournit les outils de compilation de base (git, clang) requis par Homebrew. |
| **OpenOCD** | Permet de communiquer avec la puce du Buddy board (flash, debug via JTAG/SWD). |
| **jimtcl** | Dépendance interne d'OpenOCD (interpréteur Tcl). Installée automatiquement, jamais utilisée directement. |
| **Git** | Pour cloner et gérer le dépôt source du firmware. |
| **Python 3 (venv)** | Le script de build (`build.py`) est écrit en Python. L'environnement virtuel (venv) isole ses dépendances du reste du système. |
| **xPack arm-none-eabi-gcc 13.3.1** | Le compilateur ARM qui transforme le code C/C++ du firmware en binaire exécutable par le microcontrôleur de l'imprimante. **Important** : c'est une version compilée nativement pour Apple Silicon (contrairement au compilateur téléchargé automatiquement par le script Prusa, qui est en x86_64 et nécessite Rosetta). La version 13.3.1 exacte est requise (une version plus récente comme 14.x déclenche un garde-fou de sécurité dans le code source de Prusa). |

**Pourquoi ne pas utiliser le compilateur téléchargé automatiquement par le script Prusa ?**
Le script `build.py` télécharge par défaut un compilateur ARM en version Intel (x86_64), pensé pour tourner via la traduction Rosetta. Sur Mac Apple Silicon sans Rosetta installé, ce compilateur est inutilisable. On le remplace donc par une version native arm64 équivalente (xPack), placée exactement à l'endroit où le script s'attend à le trouver.

---

## Étape 1 — Outils de base

```bash
xcode-select --install
```

Si Homebrew n'est pas déjà installé :
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Puis ajouter Homebrew au PATH (adapter le nom d'utilisateur) :
```bash
echo >> ~/.zprofile
echo 'eval "$(/opt/homebrew/bin/brew shellenv zsh)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv zsh)"
```

Vérification :
```bash
brew --version
```

---

## Étape 2 — Outils Prusa (OpenOCD)

```bash
brew install openocd --HEAD
```

Vérification :
```bash
openocd --version
```

*(`jimtcl` est installé automatiquement comme dépendance d'OpenOCD, aucune action nécessaire.)*

---

## Étape 3 — Cloner le dépôt du firmware

```bash
cd ~/Documents
git clone https://github.com/prusa3d/Prusa-Firmware-Buddy.git
cd Prusa-Firmware-Buddy
```

---

## Étape 4 — Environnement Python

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

⚠️ La commande `source .venv/bin/activate` est à relancer à chaque nouvelle session de terminal avant de travailler sur ce projet (le prompt affiche `(.venv)` quand c'est actif).

---

## Étape 5 — Fixer la version du firmware

Vérifier la version actuelle sur l'écran de l'imprimante (Réglages → Système), puis :

```bash
git checkout v6.5.7
```
*(remplacer par la version exacte affichée sur l'imprimante)*

---

## Étape 6 — Installer le compilateur ARM natif (xPack 13.3.1)

```bash
cd ~/Documents
curl -L -o xpack-arm-none-eabi-gcc-13.3.1.tar.gz \
  https://github.com/xpack-dev-tools/arm-none-eabi-gcc-xpack/releases/download/v13.3.1-1.1/xpack-arm-none-eabi-gcc-13.3.1-1.1-darwin-arm64.tar.gz

mkdir -p ~/xpack-arm-none-eabi-gcc-13.3.1
tar -xzf xpack-arm-none-eabi-gcc-13.3.1.tar.gz -C ~/xpack-arm-none-eabi-gcc-13.3.1 --strip-components=1
```

Vérification (doit afficher `arm64` et la version `13.3.1`) :
```bash
file ~/xpack-arm-none-eabi-gcc-13.3.1/bin/arm-none-eabi-gcc
~/xpack-arm-none-eabi-gcc-13.3.1/bin/arm-none-eabi-gcc --version
```

Nettoyage de l'archive (plus utile une fois extraite) :
```bash
rm ~/Documents/xpack-arm-none-eabi-gcc-13.3.1.tar.gz
```

---

## Étape 7 — Brancher le compilateur natif à la place de celui téléchargé par le script

```bash
cd ~/Documents/Prusa-Firmware-Buddy
rm -rf .dependencies/gcc-arm-none-eabi-13.3.1
ln -s ~/xpack-arm-none-eabi-gcc-13.3.1 .dependencies/gcc-arm-none-eabi-13.3.1
```

Cette étape doit être **refaite à chaque fois que le dossier `.dependencies/` est régénéré** (par exemple après un `git clean` profond ou une réinstallation complète du dépôt), car le script de build recrée ce dossier automatiquement s'il ne le trouve pas.

---

## Étape 8 — Compiler le firmware

```bash
export PATH="$HOME/xpack-arm-none-eabi-gcc-13.3.1/bin:$PATH"
rm -rf build/
./utils/build.py --preset coreone --build-type release --final
```

Compilation longue (10-20 minutes selon le Mac). Un succès se termine par :
```
Building finished: 2 success, 0 failure(s).
coreone_release_boot    SUCCESS
coreone_release_noboot SUCCESS
```

Le firmware compilé (`.bbf`, à copier sur clé USB pour flasher) se trouve dans :
```bash
ls -la ~/Documents/Prusa-Firmware-Buddy/build/products/
```

---

## Récapitulatif — à faire à chaque nouvelle session de terminal

```bash
cd ~/Documents/Prusa-Firmware-Buddy
source .venv/bin/activate
export PATH="$HOME/xpack-arm-none-eabi-gcc-13.3.1/bin:$PATH"
```

## Récapitulatif — à refaire AVANT CHAQUE build (le script régénère `.dependencies/` et écrase le lien)

```bash
cd ~/Documents/Prusa-Firmware-Buddy
rm -rf .dependencies/gcc-arm-none-eabi-13.3.1
ln -s ~/xpack-arm-none-eabi-gcc-13.3.1 .dependencies/gcc-arm-none-eabi-13.3.1
```

---

## Étape 9 — Patch steps/mm poulies GT1.5 21T

Fichier concerné : `include/marlin/Configuration_COREONE.h`, ligne ~547.

Valeur stock : `{ 100, 100, 400, 380 }` (ordre : X, Y, Z, E)
Valeur patchée : `{ 98.44, 98.44, 400, 380 }` (X et Y modifiés, Z et E inchangés)

```bash
cd ~/Documents/Prusa-Firmware-Buddy
sed -i '' 's/{ 100, 100, 400, 380 }/{ 98.44, 98.44, 400, 380 }/' include/marlin/Configuration_COREONE.h
```

Vérification :
```bash
sed -n '547,549p' include/marlin/Configuration_COREONE.h
```

Puis recompiler en suivant l'étape 8 (en n'oubliant pas de refaire le lien symbolique juste avant).

---

## Étape 10 — Récupérer le bon fichier `.bbf`

Le build génère deux fichiers `.bbf` dans `build/products/` :

| Fichier | Rôle | À utiliser ? |
|---|---|---|
| `coreone_release_boot_X.X.X.bbf` | Firmware **+** bootloader inclus. C'est le format utilisé pour une mise à jour normale via clé USB, identique à ce que Prusa distribue officiellement. | ✅ **Oui, c'est celui-ci** |
| `coreone_release_noboot_X.X.X.bbf` | Firmware seul, sans bootloader. Réservé à des cas très spécifiques (carte électronique custom). | ❌ Non, sauf cas particulier |

**Méthode utilisée : transfert direct via PrusaSlicer** (pas de clé USB nécessaire)

1. Ouvrir PrusaSlicer
2. Aller dans l'onglet de connexion à l'imprimante (icône imprimante, en haut à droite — nécessite que l'imprimante soit connectée en réseau/PrusaConnect ou en USB direct selon la config)
3. Glisser-déposer le fichier `coreone_release_boot_X.X.X.bbf` (trouvable via le Finder dans `~/Documents/Prusa-Firmware-Buddy/build/products/`) sur l'interface de transfert de PrusaSlicer
4. Le fichier est envoyé directement à l'imprimante, qui propose ensuite la mise à jour comme si le fichier avait été déposé sur une clé USB

---

## Étape 11 — Casser le scellé "appendix" (obligatoire, une seule fois)

**Qu'est-ce que c'est ?** Une sécurité matérielle physique sur la carte xBuddy — une petite languette de circuit imprimé (symbole "!") qui, tant qu'elle est intacte, force le bootloader à refuser tout firmware non signé par la clé privée de Prusa. La casser indique au bootloader d'accepter du firmware custom. **Irréversible, mais ne casse pas la garantie** (documenté officiellement par Prusa).

Procédure :
1. Éteindre et débrancher complètement l'imprimante du secteur
2. Attendre quelques minutes que l'alimentation se décharge
3. Ouvrir le boîtier électronique pour accéder à la carte xBuddy
4. Repérer la petite pièce marquée "!" — c'est l'appendix
5. Avec un petit tournevis plat fin ou une pince fine, casser délicatement la partie centrale fine du scellé
6. Refermer le boîtier, rebrancher, rallumer

Une fois cassé, lors de la mise à jour (via PrusaSlicer ou clé USB), l'écran affiche un avertissement *"Warning! Firmware signature validation failed"* — c'est normal, il faut valider/ignorer pour poursuivre l'installation.

Source officielle : https://help.prusa3d.com/article/flashing-custom-firmware-core-one-l-core-one-mk4-s-mk3-9-s-mk3-5-s_814967
