---
title: ABSyncs UVD — Disque Virtuel Unifié pour Windows
product: ABSyncs
author: ouadfeul walid
company: ABSyncs Software
website: https://absyncs.xyz
---

<p align="center">
  <img src="logo.png" alt="Logo ABSyncs" width="88" />
</p>

<h1 align="center">ABSyncs Unified Virtual Drive (UVD)</h1>

<p align="center">
  <b>Unifiez SSD locaux, SMB, NFSv3, FTP et SFTP, WebDAV, S3, Google Drive, OneDrive &amp; Dropbox sous une seule lettre de lecteur Windows</b><br/>
  Interface disponible en <b>English</b>, <b>Français</b> &amp; <b>العربية (RTL)</b>.
</p>

<p align="center">
  <a href="README.md">English</a> •
  🌐 <b>Français</b> •
  <a href="README.ar.md">العربية</a>
</p>

<p align="center">
  <a href="https://absyncs.xyz/#uvd">Site officiel (absyncs.xyz)</a> •
  <a href="https://github.com/Owalid-Mez/absyncs-uvd-installer/releases/download/v1.0.2/ABSyncs-UVD-Setup-1.0.2.exe">Télécharger v1.0.2</a> •
  <a href="#captures-décran">Captures</a> •
  <a href="#tarifs--licence">Tarifs &amp; Licence</a>
</p>

---

## Téléchargement (`v1.0.2`)

- [**`ABSyncs-UVD-Setup-1.0.2.exe`**](https://github.com/Owalid-Mez/absyncs-uvd-installer/releases/download/v1.0.2/ABSyncs-UVD-Setup-1.0.2.exe) — Installeur Windows 10/11 x64 tout-en-un (**inclut .NET 10 et les composants ABSyncs UVD**. Le CLI Windows est inclus sous `uvd\ABSyncs-UVD-CLI.exe`.

---

## Fonctionnalités clés

- **Application multilingue (EN / FR / AR) :** Interface complète en **Français**, **Anglais** et **Arabe (RTL)**.
- **Disque virtuel unifié (10 protocoles — `U:`, `G:`, `P:`...) :** Combine locaux, SMB NAS, NFSv3, FTP et SFTP, **WebDAV**, **S3** (AWS S3, R2, MinIO, Wasabi, B2), **Google Drive**, **OneDrive** et **Dropbox** (connexion navigateur OAuth 2.0) avec **nom de volume personnalisable**.
- **Mode Miroir (`Sync ON`) ou Mode Pool (`Sync OFF`) :** Réplication automatique en arrière-plan ou pool combiné intelligent (**Plus rapide + Plus grand espace libre**).
- **Turbo Copy & Parallel Chunks :** Copie multi-flux LAN, barre de progression `%` en temps réel et graphique circulaire par destination.
- **Sécurité DPAPI & Activation hors ligne :** Identifiants chiffrés par session Windows et activation par fichier `.abslic`.

---

## Captures d'écran

| Interface sombre | Interface claire | Explorateur Windows |
| --- | --- | --- |
| ![Interface sombre ABSyncs](screenshots/interface-dark.png) | ![Interface claire ABSyncs](screenshots/interface-light.png) | ![Disque virtuel dans Windows Explorer](screenshots/windows-explorer.png) |

---
**Comptes cloud :** Ajoutez plusieurs comptes Google Drive ou Dropbox comme destinations séparées sur un même disque virtuel, ou répartissez-les sur plusieurs disques.
## Tarifs & Licence

Profitez d'un **essai gratuit complet de 14 jours** (destinations illimitées, sans carte bancaire).

| Formule | Tarif (USD) | Tarif (DZD) | Destinations & Portée |
| --- | --- | --- | --- |
| **Starter (Gratuit)** | **$0** | **0 DZD** | **14 jours illimités**, puis **2 destinations** gratuites à vie |
| **Personal** *(1 PC)* | **19 $ / an** | **4 500 DZD / an** | 1 disque virtuel · 8 destinations maximum |
| **UVD** *(Windows + Linux CLI/service)* | **39 $ / an** | **9 500 DZD / an** | Disques virtuels et destinations illimités · un PC |

### Activation (Hors ligne)
1. Installez **ABSyncs UVD** puis cliquez sur **`Licence / Activer`**.
2. Cliquez sur **`Générer fichier demande (.absreq)...`**.
3. Envoyez votre fichier `.absreq` par email (**[Walid.ouadfeul@gmail.com](mailto:Walid.ouadfeul@gmail.com)**) ou appelez le **`+213 541 12 05 39` (`0541 12 05 39`)**.
4. Importez le fichier `.abslic` reçu pour débloquer instantanément toutes vos destinations.

---

## Support & Contact

- **Site web :** [https://absyncs.xyz/#uvd](https://absyncs.xyz/#uvd)
- **Email :** [Walid.ouadfeul@gmail.com](mailto:Walid.ouadfeul@gmail.com)
- **Téléphone :** `+213 541 12 05 39` (`0541 12 05 39`) — [Appeler](tel:+213541120539)
- **Auteur :** ouadfeul walid — **ABSyncs Software** — Copyright © 2026


### Documentation CLI
Consultez le [Guide CLI ABSyncs UVD](docs/ABSyncs-UVD-CLI-Guide.md) pour les commandes et le service Linux.

Consultez aussi le [Guide de configuration des destinations](docs/ABSyncs-UVD-Destination-Setup-Guide.md) pour les étapes de configuration de chaque type de stockage.









