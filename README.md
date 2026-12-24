<div align="center">

# 🎤 Karaoké maison

**Vos musiques, votre écran, et les téléphones de vos invités comme télécommandes.**

🌐 **[Découvrir le site officiel — présentation détaillée, fonctionnalités et téléchargements](https://karaoke-app-eqw.pages.dev)**

Python 3.10+ · Windows · macOS · Linux · Docker · Interface en français

[Aperçu](#-aperçu) · [Fonctions](#-fonctionnalités) · [Installation](#-installation) · [Utilisation](#-première-soirée) · [Dépannage](#-dépannage)

</div>

---

## ✨ En bref

Un ordinateur branché à la télé lance le karaoké. Les invités scannent un QR code, choisissent une chanson et suivent leur tour depuis leur navigateur. **Aucune application à installer sur les téléphones, aucun compte à créer.**

- 🏠 **En local** : vos fichiers restent sur votre ordinateur.
- 📱 **File d'attente partagée** depuis les téléphones.
- 📝 **Paroles synchronisées** avec remplissage progressif de la ligne.
- 🎛️ **Régie complète** protégée par un code PIN.
- 🪶 **Aucune dépendance obligatoire** : la bibliothèque standard de Python suffit.

## 📸 Aperçu

### Écran TV : accueil
![Écran d'accueil avec les QR codes](docs/tv-accueil.png)

### Écran TV : pendant une chanson
![Paroles synchronisées](docs/tv-chanson.png)

### Téléphone des invités
<img src="docs/invite.png" alt="Page invité sur téléphone" width="320">

### Régie
![Page d'administration](docs/regie.png)

*Captures réalisées avec des chansons fictives.*

## 🎯 Fonctionnalités

### 📱 Pour les invités
| Fonction | Détail |
|---|---|
| Recherche | Par titre, artiste ou album, sans tenir compte des accents |
| Filtres | Par artiste et par genre |
| Au hasard / Favoris | Une chanson surprise, ou sa propre liste gardée sur le téléphone |
| Mon tour | Position, temps d'attente estimé, vibration quand on est le prochain (si le téléphone le permet) |
| Annulation | Retirer ses propres demandes |
| Historique | Redemander une chanson déjà choisie |
| Réactions | 👏 ❤️ 🔥 😂 🎉 🤩 👍 😮 qui s'envolent sur la télé |
| Suggestions | Proposer une chanson manquante |

### 📺 Pour l'écran TV
- QR code vers la page invité, et QR code Wi-Fi si le réseau est renseigné.
- Annonce « Au micro » avant chaque chanson, avec le score de réactions du chanteur précédent.
- Paroles ligne par ligne, compte à rebours avant la première, confettis à la fin.
- Lecture des vidéos, pochettes, heure, prochaines chansons et annonces.
- Décor automatique selon le nom de la soirée (Noël, nouvel an, anniversaire, mariage, Halloween, été, années 80…).

### 🎛️ Pour la régie (`/admin`)
| Onglet | Ce qu'on y fait |
|---|---|
| 🎤 En direct | Pause, suivante, recommencer, ±10 s, volume, vitesse (70 à 130 %), atténuation de la voix, calage des paroles, entracte, annonce |
| 📋 File | Réordonner, mélanger, vider, fermer les demandes, limite par personne, « chacun son tour », remplissage automatique |
| 🎵 Chansons | Envoyer des fichiers, lancer, ajouter, éditer les paroles, mettre à la corbeille |
| 📊 Stats | Suggestions, chansons et chanteurs les plus fréquents, les plus applaudis, export CSV |
| ⚙️ Réglages | Thème (Nuit, Néon, Scène, Grand contraste), nom de soirée, message, Wi-Fi, image de fond |
| 🎉 Soirées | Préréglages : Anniversaire, Noël, Nouvel an, Mariage, Années 80, Enfants, ou les vôtres |

## 🧩 Comment ça marche

```mermaid
flowchart LR
    T["📱 Invités"] -- "ajoutent des chansons" --> S["💻 karaoke.py"]
    R["🎛️ Régie"] -- "pilote (PIN)" --> S
    S -- "musiques et paroles" --> TV["📺 Écran TV"]
    S --- D[("karaoke.db")]
    S -. "paroles manquantes" .-> L["lrclib.net"]
```

## 🚀 Installation

```bash
git clone https://github.com/<votre-compte>/<votre-depot>.git
cd <votre-depot>
```

Vous pouvez aussi utiliser **Code → Download ZIP** sur GitHub.

### 🪟 Windows
1. Installez [Python 3.10 ou plus récent](https://www.python.org/downloads/).
2. Double-cliquez sur `Lancer le karaoke.bat`.
3. Autorisez l'accès sur les réseaux privés si le pare-feu le demande.

### 🍎 macOS
1. Installez Python 3.10 ou plus récent.
2. Double-cliquez sur `Lancer le karaoke.command` (ou lancez `python3 karaoke.py`).
3. En cas de blocage : *Réglages Système → Confidentialité et sécurité → Ouvrir quand même*.

### 🐧 Linux
```bash
sh lancer.sh
```

### 🐳 Docker
```bash
cp .env.example .env
# Dans .env : KARAOKE_URL=http://ADRESSE-IP-DE-L-ORDINATEUR:8765
docker compose up -d --build
docker compose logs        # affiche le code PIN
```
Les chansons vont dans `donnees/musiques/`. L'écran TV s'ouvre à la main : `http://localhost:8765/tv?pin=VOTRE_PIN`.

## 🎉 Première soirée

1. **Ajoutez vos chansons** dans `musiques/` (ou depuis l'onglet *Chansons*).
2. **Lancez le karaoké** : la fenêtre affiche les adresses et le code PIN.
3. **Sur l'écran TV**, touchez « Toucher pour démarrer » (nécessaire pour le son et le plein écran).
4. **Dans la régie**, renseignez le nom de la soirée et le Wi-Fi.
5. **Les invités scannent** le QR code, donnent leur prénom et choisissent.

### ⌨️ Raccourcis clavier
| Touche | Action | Où |
|---|---|---|
| `Espace` | Pause / reprise | TV, régie |
| `N` | Chanson suivante | TV, régie |
| `F` | Plein écran | TV |

## 🎵 Organiser sa musique

Formats : `mp3`, `m4a`, `ogg`, `wav`, `flac`, `mp4`, `webm` (la lecture dépend aussi du navigateur de l'écran TV).

```text
musiques/
├── Pop/
│   ├── Artiste - Titre.mp3
│   └── Artiste - Titre.lrc    ← paroles, même nom
└── Enfants/
    └── Artiste - Comptine.m4a
```

- Le nom `Artiste - Titre` aide à la recherche des paroles.
- Un sous-dossier sert de genre si le fichier n'en indique pas.
- Envoi depuis la régie : 300 Mo maximum par fichier, doublons refusés.

### Paroles
Format LRC, une ligne par phrase :
```text
[00:12.50]Première phrase
[00:17.80]Deuxième phrase
```
S'il n'y a pas de fichier `.lrc` (fichiers audio), l'appli cherche sur [lrclib.net](https://lrclib.net). En option, elle peut transcrire l'audio elle-même :
```bash
python -m pip install faster-whisper
```
Le modèle est téléchargé à la première utilisation ; la transcription peut contenir des erreurs. L'image Docker fournie ne l'inclut pas.

## ⚙️ Configuration

| Variable | Rôle | Par défaut |
|---|---|---|
| `KARAOKE_DONNEES` | Dossier des données et des musiques | Dossier du programme (`/data` avec Docker) |
| `KARAOKE_PORT` | Port d'écoute | 80, sinon 8080, 8765, puis un port libre (8765 avec Docker) |
| `KARAOKE_URL` | Adresse affichée et encodée dans le QR code | Détectée automatiquement |

Avec Docker, pour changer de port, adaptez `docker-compose.yml` et `.env`.

### 💾 Sauvegarde
Copiez `musiques/`, `karaoke.db`, `config.json`, `pin.txt` et `fond.img` (avec Docker : tout `donnees/`).

## 🔒 Sécurité et vie privée

- Code PIN à 6 chiffres, généré au premier lancement et conservé dans `pin.txt`.
- Après 10 essais ratés en 5 minutes, l'adresse est temporairement bloquée.
- Les demandes et les réactions trop rapprochées sont limitées.
- Le trafic est en **HTTP, sans chiffrement** : utilisez un Wi-Fi de confiance et **n'ouvrez pas le port sur Internet tel quel**.
- L'adresse de la TV contient le PIN : ne montrez pas la barre d'adresse.
- Le mot de passe Wi-Fi saisi est affiché sur la télé.
- La recherche de paroles envoie le nom de la chanson à lrclib.net.

## 🛠️ Dépannage

| Problème | À vérifier |
|---|---|
| Le QR code ne s'ouvre pas | Même Wi-Fi, pare-feu, pas de réseau « invité » qui isole les appareils |
| Mauvaise adresse dans le QR code | Définir `KARAOKE_URL` (VPN, Docker, plusieurs cartes réseau) |
| Pas de son | Toucher le bouton de démarrage sur la TV, vérifier le volume |
| « Fichier illisible » | Convertir en MP3 ou MP4 |
| Paroles introuvables ou décalées | Renommer en `Artiste - Titre`, puis *Chercher d'autres* ou *Trop tôt / Trop tard* |
| PIN oublié | Ouvrir `pin.txt` |

## 🧪 Développement

```bash
python test_karaoke.py     # les tests utilisent une copie temporaire
```

| Fichier | Rôle |
|---|---|
| `karaoke.py` | Serveur HTTP et API |
| `interfaces.py` | Pages invité, régie et TV |
| `paroles.py` | Recherche et transcription |
| `meta.py` | Métadonnées et pochettes |
| `base.py` | SQLite, statistiques, préréglages |
| `securite.py` | PIN et limitation des demandes |
| `attente.py` | Ordre de la file |

## 🗺️ Pistes d'évolution

- [ ] Accès des invités depuis un autre réseau, de façon sécurisée
- [ ] Application Android pour la régie
- [ ] Exécutables autonomes, sans installer Python

## 🤝 Contribuer

Les idées et les signalements sont les bienvenus dans les *Issues*. Lancez les tests avant de proposer une *Pull Request*.

## 📄 Crédits et licence

- Génération des QR codes : qrcode.js, voir [`LICENSE-qrcodejs.txt`](LICENSE-qrcodejs.txt).
- Paroles en ligne : [lrclib.net](https://lrclib.net).
- Aucune licence n'est encore définie pour ce projet.

Utilisez uniquement des musiques et des paroles que vous avez le droit d'utiliser.
