# LAB 1 — Mise en place de l'environnement Mobexler
> Cours : Sécurité des applications mobiles

---

## Table des matières

- [Objectifs](#objectifs)
- [Étape 1 — Télécharger Mobexler](#étape-1--télécharger-mobexler)
- [Étape 2 — Importer l'OVA dans VMware](#étape-2--importer-lova-dans-vmware)
- [Étape 3 — Premier démarrage](#étape-3--premier-démarrage)
- [Étape 4 — Vérifier le réseau](#étape-4--vérifier-le-réseau)
- [Étape 5 — Snapshot CLEAN](#étape-5--snapshot-clean)
- [Étape 6 — Connecter la cible Android](#étape-6--connecter-la-cible-android)
- [Récapitulatif final](#récapitulatif-final)

---

## Objectifs

À la fin de ce lab, l'environnement doit permettre :

1. Démarrer Mobexler sans erreur et accéder à Internet via NAT
2. Communiquer avec une cible Android sur un réseau de lab
3. Revenir à un état propre grâce au snapshot CLEAN
4. Documenter les éléments critiques pour reproductibilité

---

## Étape 1 — Télécharger Mobexler

### Téléchargement

Télécharger l'OVA depuis le lien officiel.

## Étape 2 — Importer l'OVA dans VMware

### 2.1 Import

1. VMware → **Open a Virtual Machine**
2. Sélectionner le fichier `.ova`
3. Suivre l'assistant d'import

### 2.2 Configuration réseau

Après l'import : **Edit Virtual Machine Settings → Network Adapter**

| Carte | Mode | Rôle |
|---|---|---|
| Network Adapter | **NAT** | Accès Internet pour la VM |
| Network Adapter 2 | **Host-only** | Réseau labo — communication avec la cible Android |

><img width="955" height="407" alt="Capture d&#39;écran 2026-04-23 201715" src="https://github.com/user-attachments/assets/73c33141-6791-4d66-ad07-21db9dcc71ca" />



## Étape 3 — Premier démarrage

1. Cliquer **Power on this virtual machine**
2. Identifiants de connexion :

| Champ | Valeur |
|---|---|
| Username | `mobexler` |
| Password | `mobexler` |

> <img width="961" height="966" alt="Capture d&#39;écran 2026-04-23 205017" src="https://github.com/user-attachments/assets/3f07922e-f478-43b5-9c35-6b84822f8902" />





## Étape 4 — Vérifier le réseau

Ouvrir un terminal dans Mobexler et exécuter les commandes suivantes.

### 4.1 Vérifier les interfaces

```bash
ip a
```

Interfaces attendues :

| Interface | Réseau | Rôle |
|---|---|---|
| `ens33` | `192.168.59.x` | NAT — Internet |
| `ens34` | `192.168.38.x` | Host-only — labo |

### 4.2 Forcer DHCP si nécessaire

Si une interface n'a pas d'IP :

```bash
sudo dhclient ens33
```

### 4.3 Vérifier la route par défaut

```bash
ip route
```

> <img width="961" height="122" alt="Capture d&#39;écran 2026-04-23 201835" src="https://github.com/user-attachments/assets/deec5fdd-52eb-468c-9c89-0c415e7d054c" />


### 4.4 Tester Internet

```bash
ping -c 2 8.8.8.8
ping -c 2 google.com
```

><img width="943" height="373" alt="Capture d&#39;écran 2026-04-23 201810" src="https://github.com/user-attachments/assets/71f64597-7478-4ff8-a0dc-c8894423406f" />



## Étape 5 — Snapshot CLEAN

Créer le snapshot **après** validation du réseau.

### VMware

1. Menu **VM → Snapshot → Take Snapshot**
2. Renseigner :
3. Cliquer **Take Snapshot**

> <img width="952" height="628" alt="Capture d&#39;écran 2026-04-23 201921" src="https://github.com/user-attachments/assets/896a9374-4058-481c-bf61-c4a45ad247b4" />

> <img width="1910" height="816" alt="image" src="https://github.com/user-attachments/assets/e743ea40-09b2-4358-b47e-329cb1610cb7" />

> 💡 Le snapshot est un point de restauration : à chaque lab modifiant le système (proxy, certificats, outils), un retour au snapshot remet l'état propre.


## Étape 6 — Connecter la cible Android

Deux options disponibles. Ce lab utilise **l'Option B — Émulateur Android Studio**.

---

### Option B — Émulateur Android Studio ✅ (utilisé dans ce lab)

#### B1. Lancer l'émulateur

Dans Android Studio : **Tools → Device Manager → ▶ Play**

> Si aucun AVD n'existe : Device Manager → **Create Device** → choisir un modèle (ex. Pixel 6, API 33)

><img width="626" height="900" alt="image" src="https://github.com/user-attachments/assets/78159ec8-8443-4d5c-a7d8-83dd88da9f90" />


#### B2. Activer ADB over TCP sur l'hôte Windows

Dans PowerShell, aller dans le dossier platform-tools :

```powershell
cd "$env:LOCALAPPDATA\Android\Sdk\platform-tools"
.\adb tcpip 5555
.\adb devices
```

><img width="937" height="96" alt="image" src="https://github.com/user-attachments/assets/3f5fa046-dffb-4435-8215-323ac40c5c63" />


#### B3. Configurer le port forwarding (firewall Windows)

Dans PowerShell **en administrateur** :

```powershell
# Règle portproxy — rediriger NAT:5555 vers localhost:5555
netsh interface portproxy add v4tov4 listenaddress=192.168.59.1 listenport=5555 connectaddress=127.0.0.1 connectport=5555

# Règle firewall — autoriser le port 5555
netsh advfirewall firewall add rule name="ADB_5555" protocol=TCP dir=in localip=192.168.59.1 localport=5555 action=allow

# Vérifier
netsh interface portproxy show all
```
><img width="967" height="205" alt="image" src="https://github.com/user-attachments/assets/6186712d-6291-4efb-91a1-b31e5d78da65" />


#### B4. Connecter depuis Mobexler

```bash
adb connect 192.168.59.1:5555
adb devices
```

<img width="708" height="137" alt="Capture d&#39;écran 2026-04-23 203746" src="https://github.com/user-attachments/assets/dff5c9f6-8103-4ac4-874c-0b52c426d621" />


> ℹ️ **Pourquoi Host-only ne fonctionne pas avec l'émulateur ?**
> L'émulateur Android Studio écoute uniquement sur `127.0.0.1` de l'hôte Windows.
> La carte Host-only (`192.168.38.1`) n'est pas joignable par l'émulateur.
> Le port forwarding via VMnet8 (NAT) fait le pont : `192.168.59.1:5555 → 127.0.0.1:5555`.


## Récapitulatif final

| Élément | Valeur | Statut |
|---|---|---|
| Hyperviseur | VMware Workstation 17.5 | ✅ |
| Interface NAT | `ens33` — `192.168.59.x` | ✅ |
| Interface Host-only | `ens34` — `192.168.38.x` | ✅ |
| Gateway NAT | `192.168.59.2` | ✅ |
| Snapshot | `CLEAN_BASELINE_TP1` | ✅ |
| ADB endpoint | `192.168.59.1:5555` | ✅ |
| Cible Android | Émulateur Android Studio | ✅ |
