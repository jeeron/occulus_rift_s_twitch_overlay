# VR Twitch Chat Overlay (SteamVR / Rift S) — Anonyme (sans OAuth)

Affiche le **chat Twitch** directement dans votre **casque VR** via **SteamVR**.  
- Connexion **anonyme** (lecture seule, **pas d’OAuth**).  
- **Bannière** en haut (logo optionnel) pour les derniers messages.  
- **Texte lisible en jeu** : polices TTF, tailles réelles, **contour** configurable.  
- **Transparence** possible, couleurs personnalisables.  
- **Position**/taille **physique** dans l’espace VR (mètres & degrés).  
- Fichier **`.ini`** facultatif pour lancer sans arguments.

> ℹ️ L’overlay est **head-locked** (il suit la tête). Nécessite **SteamVR lancé**.

---

## Sommaire
- [Prérequis](#prérequis)
- [Téléchargement / Installation](#téléchargement--installation)
- [Lancement rapide](#lancement-rapide)
- [Configuration `.ini`](#configuration-ini)
- [Toutes les options (.ini & CLI)](#toutes-les-options-ini--cli)
- [Exemples](#exemples)
- [Dépannage](#dépannage)
- [Compilation en .exe (développeurs)](#compilation-en-exe-développeurs)
- [Licence](#licence)

---

## Prérequis
- **Windows** + **SteamVR** installé et **lancé** (Index / WMR / Rift S via SteamVR, etc.).
- Internet (lecture IRC Twitch).  
- (Option source) **Python 3.9+** avec `pip` si vous n’utilisez pas l’exécutable.

---

## Téléchargement / Installation

### A) Utilisateur (exécutable)
1. Placez `VR_Twitch_Chat_Overlay.exe` dans un dossier à vous.  
2. (Optionnel) Créez `vr_twitch_chat_overlay.ini` **à côté** de l’exe (voir plus bas).

### B) Depuis les sources (Python)
pip install pillow numpy openvr
lancement : python vr_twitch_chat_overlay.py --channel votre_chaine

## Lancement rapide

### Avec `.ini` (recommandé)
Placez `vr_twitch_chat_overlay.ini` à côté de l’exe puis **double-cliquez** l’exe.

Toutes les options (.ini & CLI)

En .ini, utilisez nom_option = valeur. En CLI, --nom_option valeur.
Les booléens sont true/false (en CLI : simple présence du --flag).

Option	Type / défaut	Description

channel	str (obligatoire)	Nom de chaîne Twitch (sans @).
self-name	str (défaut: channel)	Votre pseudo (masquage, bannière).
config (CLI)	path	Chemin d’un .ini (sinon vr_twitch_chat_overlay.ini à côté de l’exe).
transparent	bool=false	Fond panneau + bannière transparents et overlay alpha=100%.
alpha-bg	float=0.94	Opacité du panneau (0–1). Ignoré si transparent=true.
bg-color	#121214	Couleur de fond panneau/bannière.
color-msg	#EBEBEB	Couleur du texte des messages.
color-nick	#96C8FF	Couleur des pseudos.
color-sys	#FFF5B4	Couleur des messages système.
stroke-width	int=2	Épaisseur du contour du texte (fallback compatible Pillow).
stroke-alpha	0–255 (220)	Opacité du contour.
stroke-color	#000000	Couleur du contour.
img-w / img-h	int=0/0	Taille base texture (px). Si 0 → 900×1200 par défaut.
scale	float=1.0	Échelle globale du rendu.
font-msg / font-nick / font-sys / font-banner	int	Tailles de texte (pt).
wrap	int=58	Largeur approx. (colonnes) avant retour à la ligne.
bottom-pad	int=240	Marge interne en bas du panneau (px base).
chat-retain-seconds	float=0	Durée d’affichage des messages (panneau). 0 = illimité.
font-file-msg / font-file-nick / font-file-sys / font-file-banner	path	Forcer des polices TTF/OTF précises.
banner-seconds	float=10.0	Durée d’affichage en bannière (0 = pas de bannière).
banner-img	path	Logo/PNG/JPG affiché à gauche dans la bannière.
banner-height	int=160	Hauteur de la bannière (px base).
banner-bg-alpha	float=0.98	Opacité de la bannière (0–1).
banner-all	bool=false	Inclure aussi les messages non-système en bannière.
show-self-in-banner	bool=false	Afficher vos messages en bannière (sinon ignorés).
banner-hide-systems	bool=false	Masquer les messages système en bannière.
banner-hide-tags	CSV="JOIN,ROOMSTATE"	Tags système à masquer en bannière.
hide-my-nick	bool=false	Ne pas afficher votre pseudo (panneau + bannière).
strip-nick-prefixes	CSV	Préfixes à retirer des pseudos (ex. jeeron,jeeron_).
no-auto-strip-channel-prefix	bool=false	Ne pas retirer le nom de chaîne si préfixe.
overlay-width	float=1.0	Largeur physique de l’overlay (m).
overlay-alpha	float=0.95	Opacité de l’overlay SteamVR (0–1).
distance	float=2.0	Distance en m devant le HMD.
x / y	float=0.26 / 0.12	Position latérale / hauteur (m).
yaw	float=-3.0	Rotation (degrés).
no-flip-y	bool=false	Désactive le flip vertical (utile selon drivers).





