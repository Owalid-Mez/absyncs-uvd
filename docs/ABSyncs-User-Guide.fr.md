---
title: ABSyncs — Guide complet de l'utilisateur et de l'administrateur
product: ABSyncs
author: ouadfeul walid
company: ABSyncs Software
website: https://absyncs.xyz
copyright: Copyright © 2026 ABSyncs Software
---

# ABSyncs — Guide complet de l'utilisateur et de l'administrateur

> **Langues :** [English (`ABSyncs-User-Guide.md`)](ABSyncs-User-Guide.md) | 🌐 **Français** | [العربية (`ABSyncs-User-Guide.ar.md`)](ABSyncs-User-Guide.ar.md)
>
> **Documentation modifiable :** Ce fichier (`docs/ABSyncs-User-Guide.fr.md`) est le manuel français complet d'**ABSyncs**. Exécutez `.\build-release.ps1` après modification pour actualiser les fichiers dans `release/`.
>
> **Auteur :** ouadfeul walid — **ABSyncs Software** ([https://absyncs.xyz](https://absyncs.xyz)) — Tél : **+213 541 12 05 39** (`0541 12 05 39`) — Email : `Walid.ouadfeul@gmail.com` — Copyright © 2026

---

## Table des matières

1. [Qu'est-ce qu'ABSyncs ?](#1-quest-ce-quabsyncs-)
2. [Prérequis et lancement correct](#2-prérequis-et-lancement-correct)
3. [Modes de fonctionnement : Synchro ON (Miroir) vs Synchro OFF (Mode Pool)](#3-modes-de-fonctionnement--synchro-on-miroir-vs-synchro-off-mode-pool)
4. [Icône système et menu contextuel](#4-icône-système-et-menu-contextuel)
5. [Tableau de bord — Sections, boutons et graphiques](#5-tableau-de-bord--sections-boutons-et-graphiques)
6. [Ajouter / Modifier une destination de stockage](#6-ajouter--modifier-une-destination-de-stockage)
7. [Paramètres Nom du disque, Synchro & Turbo Copy](#7-paramètres-nom-du-disque-synchro--turbo-copy)
8. [À propos et coordonnées de support](#8-à-propos-et-coordonnées-de-support)
9. [Interface en ligne de commande (`uvs.exe`) et options de démarrage](#9-interface-en-ligne-de-commande-uvsexe-et-options-de-démarrage)
10. [Référence complète du fichier `uvs.json`](#10-référence-complète-du-fichier-uvsjson)
11. [Sécurité & chiffrement DPAPI](#11-sécurité--chiffrement-dpapi)
12. [Placement intelligent, Turbo Copy, blocs parallèles & reprise](#12-placement-intelligent-turbo-copy-blocs-parallèles--reprise)
13. [Licences, essai gratuit 14 jours, tarifs USD/DZD et activation](#13-licences-essai-gratuit-14-jours-tarifs-usddzd-et-activation)
14. [Dépannage](#14-dépannage)

---

## 1. Qu'est-ce qu'ABSyncs ?

**ABSyncs UVD** unifie plusieurs emplacements de stockage locaux, réseau et cloud (**dossiers locaux**, **partages SMB/UNC**, **exports NFSv3**, **FTP et SFTP**, **WebDAV**, **stockage objet S3**, **Google Drive** et **Dropbox**) sous **une seule lettre de lecteur virtuelle Windows** (`G:`, `P:`, `U:`, ou toute lettre libre `D:`–`Z:`) via le moteur natif **ABSyncs Virtual Drive Engine**. Au premier lancement, la liste des destinations démarre vide : cliquez simplement sur **`+ Ajouter destination`** pour ajouter vos emplacements.

Points clés :
- **Interface multilingue (EN / FR / AR) :** Choisissez **English**, **Français** ou **العربية** (avec mise en miroir RTL native) depuis le menu de la barre d'état système. ABSyncs demande confirmation, déconnecte les disques montés puis redémarre dans la langue choisie. Les disques activés remontent si le montage automatique est activé.
- **Espace de noms unifié :** Tous les fichiers des destinations activées apparaissent ensemble dans un seul lecteur (`X:\`). L'ouverture lit automatiquement la copie en ligne la plus rapide avec bascule automatique en cas de panne.
- **Placement intelligent :** Les nouveaux fichiers sont écrits une seule fois vers la meilleure destination en ligne au lieu de bloquer sur les liens lents.
- **Deux modes flexibles :**
  - **Synchro ON (Miroir) :** Réplique automatiquement fichiers, dossiers, renommages et suppressions vers toutes les destinations en arrière-plan ; met en pause proprement si une cible passe hors ligne.
  - **Synchro OFF (Mode Pool) :** Stocke une seule copie sur la destination la plus rapide avec le plus d'espace libre et affiche la **capacité totale cumulée** dans l'Explorateur.
- **Turbo Copy & Parallel Chunks :** Écriture asynchrone tamponnée avec pré-allocation, plus découpage multi-flux en parallèle sur LAN (`Local` et `SMB`).
- **Protection Windows DPAPI :** Les mots de passe, identifiants et phrases secrètes SSH sont chiffrés avec **Windows DPAPI (`CurrentUser`)**.

---

## 2. Prérequis et lancement correct

1. **Windows 10 / 11 (x64)** avec **.NET 10 Desktop Runtime** (inclus dans l'installeur complet).
2. **Pilote noyau ABSyncs Virtual Drive** (inclus et installé silencieusement par `ABSyncs-Setup.exe`).

### Règle importante Windows UAC (Lancement sans élévation)
- **Lancez toujours `ABSyncs.exe` normalement (sans « Exécuter en tant qu'administrateur »).**
- Sous Windows, le moteur de lecteur virtuel monte la lettre de lecteur dans la session de l'appelant. Une exécution avec élévation masque la lettre dans l'Explorateur Windows standard.

---

## 3. Modes de fonctionnement : Synchro ON (Miroir) vs Synchro OFF (Mode Pool)

| Critère | **Synchro : ON (Mode Miroir)** | **Synchro : OFF (Mode Pool)** |
| --- | --- | --- |
| **Écriture** | Écrit une fois sur la destination la plus rapide puis met en file `UpsertFile` pour répliquer vers les autres. | Écrit **une seule copie** ; aucune tâche de réplication créée. |
| **Fichiers existants** | Si `SyncDiscoveredExistingFiles = true`, réplique les fichiers manquants entre cibles. | Toutes les cibles restent visibles ensemble sans copie supplémentaire. |
| **Placement intelligent** | Privilégie la latence la plus faible et le débit le plus rapide (`Local > SMB > NFS > WebDAV > FTP et SFTP > S3 > Google Drive / Dropbox`). | Combine **Vitesse + Plus grand espace libre** : petits fichiers (`< 32 Mo`) sur la cible rapide, gros transferts (`>= 32 Mo`) vers la destination ayant le plus d'espace libre. |
| **Taille affichée dans l'Explorateur** | Limitée par la plus petite destination accessible en écriture (`Min`). | Affiche la **capacité combinée totale** (`Somme`) des destinations actives. |

---

## 4. Icône système et menu contextuel

- **Point vert :** Lecteur monté, toutes les destinations activées sont en ligne, file vide.
- **Point orange :** Lecteur monté, synchronisation active, éléments en file ou cible partiellement hors ligne.
- **Point rouge :** Lecteur démonté (arrêté) ou aucune destination disponible en écriture.
- **Clic gauche / Clic droit :** Ouvre le menu ABSyncs complet (`Ouvrir le lecteur`, `Tableau de bord ABSyncs...`, `Monter/Démonter`, `Lettre du lecteur`, `Synchroniser maintenant`, `Tester les destinations`, `Destinations`, `Mode de synchro`, `Nom disque, Synchro & Turbo`, `Language / Langue / اللغة`, `Licence / Activer`, `À propos`, `Quitter`).
- **Double-clic :** Ouvre ou met au premier plan le tableau de bord.

---

## 5. Tableau de bord — Sections, boutons et graphiques

![Tableau de bord ABSyncs](capture/interface-dark.png)

- **En-tête :** Logo ABSyncs, cible d'écriture intelligente en direct, nom du volume + chemin `uvs.json`, et badge d'état **`● X: MONTÉ`** / **`● X: ARRÊTÉ`**.
- **Barre d'outils :**
  - `Monter X:` / `Démonter le lecteur`, sélecteur de lettre + `Appliquer lecteur`, champ **Nom du disque virtuel** (32 car. max) + `Appliquer nom`, `Ouvrir X:\`.
  - `Synchroniser`, `Tester débits`, `Synchro : ON (Miroir)` / `OFF (Pool)`, `Turbo : ON (4x)`, `+ Ajouter destination`, `Modifier / Identifiants`, `Supprimer`, `Chiffrer secrets`, `Réinitialiser catalogue`, `Éditer uvs.json`, `Recharger config`, `Essai / Licence`, `À propos`.
- **Tableau des destinations & Graphique circulaire :** Affiche état (`EN LIGNE`, `HORS LIGNE`, `DÉSACTIVÉ`, `LIMITE D'ESSAI`), latence, débit, espace libre, et graphique circulaire **Fichiers copiés par côté** :

![État synchronisé ABSyncs](capture/interface-light.png)

- **Barre de progression `%` et file de synchronisation :** Priorité automatique aux métadonnées, puis petits fichiers (`<= 64 Mo`), puis grosses archives.

---

## 6. Ajouter / Modifier une destination de stockage

**Ajouter une destination**

![Fenêtre d'ajout d'une destination](capture/add-destination.png)

- Protocoles supportés : **`Local`**, **`Smb`**, **`Nfs`** (NFSv3), **`Sftp`**, **`WebDav`**, **`S3`** (AWS S3, R2, MinIO, Wasabi, B2), **`GoogleDrive`** et **`Dropbox`**.
- Champs WebDAV / S3 : **`URL / Endpoint S3`** (`EndpointUrl`), **`Bucket S3`** (`Bucket`), **`Région S3`** (`Region`), option **`Path-Style`** (`ForcePathStyle`), préfixe distant (`RemotePath`), **`Nom d'utilisateur / Access Key ID`**, et **`Mot de passe / Secret Key`**.
- Champs Google Drive / Dropbox (OAuth 2.0) : **`ID Client / App OAuth`** (`OAuthClientId`, redirection `http://localhost:53682/callback`), bouton **`Connexion navigateur`** (PKCE automatique), **`Secret Client (opt.)`**, **`Jeton d'actualisation`** (`OAuthRefreshToken`, chiffré automatiquement) et **`Sous-dossier cloud (opt.)`** (`RemotePath`).
- Bouton **`Tester connexion`** pour valider latence et espace libre en direct avant d'enregistrer.
- Option **`Chiffrer les identifiants dans uvs.json (Windows DPAPI)`** activée par défaut.

---

## 7. Paramètres Nom du disque, Synchro & Turbo Copy

- **Nom du disque virtuel (Explorateur) :** Personnalise le nom affiché dans Ce PC (`ABSyncs Unified Drive` par défaut, `1–32` caractères).
- **Turbo Copy :** Active l'écriture asynchrone tamponnée (`WriteBufferSizeBytes`, 1–8 Mo).
- **Parallel Chunks :** Découpe les gros fichiers (`>= Seuil`, défaut 4 Mo) en flux parallèles (`1–8`, défaut `4x`) sur `Local` et `SMB`.
- **Synchro arrière-plan & Réplication existante :** Permet de passer en Mode Pool (copie unique) ou Miroir complet.

---

## 8. À propos et coordonnées de support

La fenêtre **À propos** et l'écran **Licence** affichent toutes vos coordonnées :
- **Site officiel :** [https://absyncs.xyz](https://absyncs.xyz)
- **Email support & licences :** `Walid.ouadfeul@gmail.com`
- **Téléphone :** `+213 541 12 05 39` (`0541 12 05 39`) — [Appeler](tel:+213541120539)

---

## 9. Interface en ligne de commande (`uvs.exe`) et options de démarrage

### Application Tray (`ABSyncs.exe`)
```powershell
ABSyncs.exe [--config chemin\uvs.json] [--init-lang en|fr|ar] [--no-mount]
```
- `--init-lang <code>` : Utilisé automatiquement par l'installeur Windows lors du premier lancement pour initialiser `uvs.json` dans la langue choisie.

### CLI et service multi-plateforme
Consultez le [Guide CLI ABSyncs UVD](ABSyncs-UVD-CLI-Guide.md) pour les commandes et le service Linux, ainsi que le [Guide de configuration des destinations](ABSyncs-UVD-Destination-Setup-Guide.md) pour chaque type de stockage.

---

## 10. Référence complète du fichier `uvs.json`

Principales propriétés racine :
- `DriveLetter` (`"U:"`), `VolumeLabel` (`"ABSyncs Unified Drive"`), `Language` (`"en"` | `"fr"` | `"ar"`), `MetadataDatabasePath` (`"uvs_state.db"`), `EnableBackgroundSync` (`true`/`false`), `SyncDiscoveredExistingFiles` (`true`/`false`), `TurboCopy`, `Placement`, `Backends`.

---

## 11. Sécurité & chiffrement DPAPI

Les champs `Username`, `Password` et `PrivateKeyPassphrase` enregistrés avec DPAPI commencent par `dpapi:` et sont liés à la session Windows de l'utilisateur courant.

---

## 12. Placement intelligent, Turbo Copy, blocs parallèles & reprise

- **Réallocation à la taille Explorateur :** Si Windows Explorer crée un fichier de 0 octet puis appelle `SetFileSize`, ABSyncs réoriente la poignée vers la cible la plus adaptée avant le premier octet écrit.
- **Écritures atomiques :** Les copies en arrière-plan passent par `.uvs.tmp.<guid>` avant renommage atomique et nettoyage automatique au démarrage.

---

## 13. Licences, essai gratuit 14 jours, tarifs USD/DZD et activation

| Formule | Tarif (USD) | Tarif (DZD) | Destinations & Portée |
| --- | --- | --- | --- |
| **Starter (Gratuit)** | **$0** | **0 DZD** | Illimité pendant **14 jours**, puis **2 destinations** gratuites |
| **Personal** *(1 PC)* | **$19** *(+3,99 $ / suppl.)* | **4 500 DZD** *(+1 000 DZD / suppl.)* | **4 destinations** incluses *(emplacements suppl. en option)* |
| **Pro** *(Par PC)* | **19 $ / an** | **4 500 DZD / an** | **Destinations illimitées** *(8 protocoles incl. Google Drive, Dropbox, S3, WebDAV)* + support |
| **UVD** *(Windows + Linux)* | **39 $ / an** | **14 500 DZD / an** | **Disques virtuels multiples simultanés** + destinations illimitées *(Windows & Linux `.deb`)* |

### Procédure d'activation hors ligne
1. Ouvrez **Licence / Activer** dans le tableau de bord ou le menu système.
2. Cliquez sur **`Générer fichier demande (.absreq)...`**.
3. Envoyez ce fichier par email (**`Walid.ouadfeul@gmail.com`**) ou appelez le **`+213 541 12 05 39` (`0541 12 05 39`)**.
4. Chargez le fichier **`.abslic`** reçu (ou collez la clé) — toutes les destinations sont débloquées instantanément.

---

## 14. Dépannage

| Symptôme | Cause probable et solution |
| --- | --- |
| **Lettre invisible dans l'Explorateur** | `ABSyncs.exe` lancé en tant qu'administrateur : quittez et relancez normalement sans élévation. Si le bandeau d'alerte pilote s'affiche, relancez `ABSyncs-Setup` pour réparer le pilote noyau ABSyncs Virtual Drive. |
| **`Synchroniser` ne met rien en file** | Vérifiez que le mode est **`Synchro : ON (Miroir)`**. Pour détecter des fichiers ajoutés manuellement hors disque virtuel, cliquez sur **`Synchroniser`**. |
| **Clé DPAPI sur un autre PC** | Les secrets DPAPI sont liés au PC/utilisateur d'origine. Ressaisissez les identifiants dans **Modifier / Identifiants** sur le nouvel ordinateur. |
| **Nom de disque inchangé dans l'Explorateur** | Utilisez le champ **Nom du disque virtuel** puis `Entrée` ou **`Appliquer nom`** pour enregistrer et actualiser immédiatement le montage. |

## Galerie de captures

| Mode sombre | Mode clair |
| --- | --- |
| ![Interface ABSyncs UVD en mode sombre](capture/interface-dark.png) | ![Interface ABSyncs UVD en mode clair](capture/interface-light.png) |

| Ajouter une destination | Réglages de destination Dropbox |
| --- | --- |
| ![Ajouter une destination](capture/add-destination.png) | ![Réglages de destination Dropbox](capture/google-drive-dropbox-onedrive.png) |

| Nouveau disque virtuel | Zone de notification |
| --- | --- |
| ![Créer un disque virtuel](capture/new-virtual-disk.png) | ![Actions de la zone de notification](capture/system-tray.png) |

![Destinations de stockage et commandes de synchronisation](capture/virtual-disk-sync-turbo.png)


