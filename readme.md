# `🌐` ︲ Documentation TP — Installation de Debian 13 sans interface graphique - DESCARTES BLEU

Ce dépôt présente un guide sur l'installation et la configuration de Debian 13 (Trixie) sans interface graphique, destiné à héberger le service de déploiement FOG du centre de formations DESCARTES BLEU.

---

## 📑 ︲ Sommaire

- [📘 ︲ Introduction](#introduction)
  - [❔ ︲ Contexte et objectifs du TP](#contexte)
  - [⚙️ ︲ Configuration de la machine virtuelle](#configuration)
- [🚀 ︲ Etapes d'installation](#etapesInstall)
  - [💿 ︲ Démarrage sur le support d'installation](#demmarrageIso)
  - [🌍 ︲ Paramètres régionaux et linguistiques](#parametreRegion)
  - [🌐 ︲ Configuration du réseau](#configurationReseau)
  - [🔑 ︲ Création des utilisateurs et des mots de passe](#utilisateurs)
  - [💾 ︲ Partitionnement du disque](#partitionnement)
  - [📦 ︲ Configuration de l'outil de gestion des paquets](#gestionPaquets)
  - [🧩 ︲ Sélection des logiciels](#selectionLogiciels)
  - [⏳ ︲ Fin de l'installation](#finInstall)
- [🏁 ︲ Finalisation](#finalisation)
  - [🔓 ︲ Première connexion et récupération de l'adresse IP](#premiereConnexion)
  - [🖧 ︲ Connexion au serveur en SSH](#connexionSSH)

---

<a id="introduction"></a>
# `📘` ︲ Introduction

---

<a id="contexte"></a>
## `❔` ︲ Contexte et objectifs du TP

> [!NOTE]
> **Ce TP s'inscrit dans le cadre de la mise en place d'un service de déploiement pour le centre de formations Descartes-Bleu.** Le centre dispose de 24 salles de TP de 18 postes chacune, qui doivent être réinstallées chaque année. L'objectif est d'installer un serveur Debian 13 sans interface graphique, qui hébergera par la suite le service de déploiement FOG (Free Open-Source Ghost).

---

<a id="configuration"></a>
## `⚙️` ︲ Configuration de la machine virtuelle

> [!NOTE]
> Pour cette installation, les spécifications suivantes ont été utilisées :

- `🧠` | **Mémoire (RAM) :** `1024 Mo`
- `💽` | **Disque Dur :** `100 Go` (dynamiquement alloué)
- `🏷️` | **Nom de la machine :** `SRV-FOG`
- `👑` | **Super-utilisateur :** `root` / `btssio`
- `👤` | **Utilisateur par défaut :** `btssio` / `btssio`
- `📡` | **Adressage IP :** `Dynamique (DHCP)` afin de récupérer une adresse du réseau local physique
- `🖥️` | **Interface graphique :** `Aucune`
- `🔐` | **Service installé :** `SSH`
- `📦` | **Virtualisation :** `Hyper-V` (ISO `Debian 13.6.0 amd64 netinst`)

> [!TIP]
> A chaque étape d'installation validée, je vous conseille de faire un `point de contrôle` (snapshot) de la machine. Comme ça si vous faites une erreur, vous pouvez revenir en arrière sans tout recommencer.

---

<a id="etapesInstall"></a>
# `🚀` ︲ Etapes d'installation

<a id="demmarrageIso"></a>
## `💿` ︲ Démarrage sur le support d'installation

> [!TIP]
> Pour afficher les captures d'écrans, cliquez sur le menu déroulant avec l'émoji : 📸

> [!NOTE]
> L'installateur Debian sans interface graphique se pilote uniquement au clavier : les `flèches` pour se déplacer dans les listes, `Tab` pour passer d'un champ à un bouton, et `Entrée` pour valider.

Au premier démarrage depuis le support d'installation de Debian 13 (ISO), le menu de l'installateur s'affiche. Sélectionnez `Install` (et non `Graphical install`, vu que l'on ne veut pas d'interface graphique) puis appuyez sur `Entrée`.

![Boot menu](captures/2026-11-16%2015_07_19-SRV-FOG%20sur%20STBN-DELL5510%20-%20Connexion%20à%20un%20ordinateur%20virtuel.png)

---

<a id="parametreRegion"></a>
## `🌍` ︲ Paramètres régionaux et linguistiques

1. Sur la page qui s'affiche `Select a language`, sélectionnez la langue à utiliser pour l'installation, qui sera aussi la langue par défaut du système. Dans notre cas nous choisirons `French - Français`. Appuyez sur `Entrée`.
2. Sur la page `Choix de votre situation géographique`, choisissez `France` puis validez avec `Entrée`. (Cela permet de définir le fuseau horaire ainsi que les paramètres régionaux du système)
3. Faites de même pour la page suivante, qui consistera à choisir la disposition du clavier, dans notre cas `Français`. Appuyez sur `Entrée`.

<details>
  <summary><strong>📸︲Sélection de la langue</strong></summary>
  <img src="captures/2026-11-16 15_07_43-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Sélection du pays</strong></summary>
  <img src="captures/2026-11-16 15_07_57-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Sélection paramètre clavier</strong></summary>
  <img src="captures/2026-11-16 15_08_11-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="configurationReseau"></a>
## `🌐` ︲ Configuration du réseau

> [!NOTE]
> L'installateur détecte la carte réseau et récupère automatiquement une adresse IP grâce au DHCP du réseau local. C'est exactement ce qui nous est demandé (adressage IP dynamique), donc il n'y a rien à configurer de ce côté là.

1. Sur la page `Configurer le réseau`, il vous est demandé de renseigner le `nom de machine`. Effacez le nom par défaut et marquez `SRV-FOG`. Appuyez sur `Continuer`.
2. La page suivante vous demande le `Domaine`. Notre serveur n'appartient à aucun domaine, vous pouvez donc laisser le champ vide et appuyer sur `Continuer`.

<details>
  <summary><strong>📸︲Nom de la machine</strong></summary>
  <img src="captures/2026-11-16 15_09_14-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Nom de domaine</strong></summary>
  <img src="captures/2026-11-16 15_09_28-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="utilisateurs"></a>
## `🔑` ︲ Création des utilisateurs et des mots de passe

> [!NOTE]
> En temps normal il est conseillé de choisir un mot de passe fort, contenant au minimum 12 caractères, minuscule, majuscule, chiffre, caractères spéciaux... Ici les identifiants nous sont imposés (et non négociables).

### Compte super-utilisateur (`root`)

1. Sur la page `Créer les utilisateurs et choisir les mots de passe`, il vous est demandé de saisir le mot de passe du super-utilisateur `root`. Dans notre cas nous marquerons `btssio`. Appuyez sur `Continuer`.
2. Confirmez le mot de passe en le tapant une seconde fois (`btssio`) puis appuyez sur `Continuer`.

<details>
  <summary><strong>📸︲Mot de passe du super-utilisateur</strong></summary>
  <img src="captures/2026-11-16 15_09_43-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-11-16 15_09_59-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

### Compte utilisateur (`btssio`)

1. L'installateur vous demande ensuite de créer un compte utilisateur, qui servira pour l'utilisation courante du système. Dans le champ `Nom complet du nouvel utilisateur`, entrez `btssio`. Appuyez sur `Continuer`.
2. Sur la page suivante, l'`Identifiant pour le compte utilisateur` est normalement déjà rempli avec `btssio`. Vérifiez le et appuyez sur `Continuer`.
3. Saisissez ensuite le mot de passe associé : `btssio`. Appuyez sur `Continuer`.
4. Confirmez le mot de passe en le tapant une seconde fois puis validez.

<details>
  <summary><strong>📸︲Nom complet et identifiant de l'utilisateur</strong></summary>
  <img src="captures/2026-11-16 15_10_10-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-11-16 15_10_19-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Mot de passe de l'utilisateur</strong></summary>
  <img src="captures/2026-11-16 15_10_33-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-11-16 15_10_44-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="partitionnement"></a>
## `💾` ︲ Partitionnement du disque

1. Sur la page `Partitionner les disques`, choisissez la méthode `Assisté - utiliser un disque entier`. Appuyez sur `Entrée`.
2. Sélectionnez le disque à partitionner, dans mon cas `SCSI1 (0,0,0) (sda) - 107.4 GB Msft Virtual Disk` (qui correspond à notre disque de `100 Go`). Appuyez sur `Entrée`.
3. Pour le schéma de partitionnement, laissez l'option `Tout dans une seule partition (recommandé pour les débutants)`. Appuyez sur `Entrée`.
4. Un récapitulatif de la table des partitions s'affiche (`ESP`, `ext4` monté sur `/` et `swap`). Si tout vous semble ok, sélectionnez `Terminer le partitionnement et appliquer les changements`.
5. Une dernière confirmation vous est demandée. Attention, par défaut c'est `Non` qui est sélectionné : déplacez vous sur `Oui` puis appuyez sur `Entrée` pour écrire les modifications sur le disque.

> [!WARNING]
> Toutes les données présentes sur le disque sélectionné seront effacées. Ici ce n'est pas grave vu que le disque de la VM est vierge.

<details>
  <summary><strong>📸︲Méthode de partitionnement</strong></summary>
  <img src="captures/2026-11-16 15_26_41-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Sélection du disque</strong></summary>
  <img src="captures/2026-11-16 15_26_55-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Schéma de partitionnement</strong></summary>
  <img src="captures/2026-11-16 15_27_37-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Récapitulatif et validation du partitionnement</strong></summary>
  <img src="captures/2026-11-16 15_27_51-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
  <br>
  <img src="captures/2026-11-16 15_27_58-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="gestionPaquets"></a>
## `📦` ︲ Configuration de l'outil de gestion des paquets

Une fois le partitionnement fait, l'installateur installe le système de base. Patientez puis passez à la configuration de l'outil de gestion des paquets (`APT`).

1. Il vous est demandé si vous voulez analyser d'autres supports d'installation. Nous n'en avons pas besoin, sélectionnez `Non` et appuyez sur `Entrée`.
2. Sur la page `Pays du miroir de l'archive Debian`, choisissez `France` (le plus proche de nous, donc le plus rapide). Appuyez sur `Entrée`.
3. Pour le `Miroir de l'archive Debian`, laissez `deb.debian.org` qui est sélectionné par défaut. Appuyez sur `Entrée`.
4. Sur la page du `Mandataire HTTP` (proxy), laissez le champ vide vu que nous n'avons pas de proxy sur notre réseau. Appuyez sur `Continuer`.

<details>
  <summary><strong>📸︲Analyse d'autres supports</strong></summary>
  <img src="captures/2026-11-16 15_29_13-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Pays du miroir</strong></summary>
  <img src="captures/2026-11-16 15_29_40-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Miroir de l'archive Debian</strong></summary>
  <img src="captures/2026-11-16 15_30_01-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Mandataire HTTP</strong></summary>
  <img src="captures/2026-11-16 15_32_53-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="selectionLogiciels"></a>
## `🧩` ︲ Sélection des logiciels

1. L'installateur vous propose de participer à l'étude statistique sur l'utilisation des paquets (`popularity-contest`). Je vous conseille de répondre `Non`, ça ne sert à rien pour notre serveur.
2. Sur la page `Sélection des logiciels`, c'est ici que l'on choisit de ne pas installer d'interface graphique. Avec les `flèches` et la touche `Espace` pour cocher/décocher :
   - `Environnement de bureau Debian` : **décoché**
   - `GNOME` (et tous les autres bureaux) : **décoché**
   - `serveur web` : **décoché**
   - `serveur SSH` : **coché**
   - `utilitaires usuels du système` : **coché**
3. Une fois la sélection faite, appuyez sur `Continuer` et patientez pendant l'installation des paquets.

> [!IMPORTANT]
> Bien penser à décocher l'environnement de bureau, sinon Debian va installer une interface graphique, ce qui n'est pas du tout ce que l'on veut pour un serveur. Et ne pas oublier de cocher `serveur SSH`, qui nous permettra d'administrer le serveur à distance.

<details>
  <summary><strong>📸︲Sélection des logiciels</strong></summary>
  <img src="captures/2026-11-16 15_34_08-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="finInstall"></a>
## `⏳` ︲ Fin de l'installation

1. Une fois les logiciels installés, l'installateur installe tout seul le programme de démarrage `GRUB` (c'est lui qui permet de démarrer Debian au lancement de la machine). Il n'y a rien à faire, patientez.
2. L'étape `Fin de l'installation` se lance ensuite et termine les derniers réglages. Patientez encore un peu.
3. Une fois fini, la page `Terminer l'installation` s'affiche. Appuyez sur `Continuer`, la machine redémarre.

> [!TIP]
> Pensez à retirer l'ISO du lecteur de la machine virtuelle, pour éviter de redémarrer à nouveau sur l'installateur.

<details>
  <summary><strong>📸︲Installation du programme de démarrage GRUB</strong></summary>
  <img src="captures/2026-11-16 15_41_22-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>
<details>
  <summary><strong>📸︲Fin de l'installation</strong></summary>
  <img src="captures/2026-11-16 15_43_51-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="finalisation"></a>
# `🏁` ︲ Finalisation

<a id="premiereConnexion"></a>
## `🔓` ︲ Première connexion et récupération de l'adresse IP

1. Après le redémarrage, aucune interface graphique ne s'affiche, seulement un terminal avec `SRV-FOG login:`.
2. Connectez vous avec le compte `btssio` et le mot de passe `btssio`. (le mot de passe ne s'affiche pas quand vous le tapez, c'est normal)
3. Pour connaître l'adresse IP récupérée par le DHCP, tapez la commande :
   ```bash
   ip a
   ```
4. Repérez la ligne `inet` de la carte réseau `eth0`. Dans mon cas l'adresse IP est `172.20.10.3/28`, soit :
   - **Adresse IP :** `172.20.10.3`

   Notez la, elle nous servira pour la connexion en SSH.

<details>
  <summary><strong>📸︲Connexion et adresse IP</strong></summary>
  <img src="captures/2026-12-07 15_14_47-SRV-FOG sur STBN-DELL5510 - Connexion à un ordinateur virtuel.png"/>
</details>

---

<a id="connexionSSH"></a>
## `🖧` ︲ Connexion au serveur en SSH

Notre serveur n'a pas d'interface graphique, il est donc beaucoup plus pratique de l'administrer à distance depuis notre poste, grâce au service SSH installé précédemment.

1. Sur votre poste Windows, ouvrez une `invite de commandes` (Win+R taper cmd).
2. Connectez vous au serveur avec le compte `btssio` en tapant la commande :
   ```cmd
   ssh btssio@172.20.10.3
   ```
3. A la première connexion, il vous est demandé d'accepter l'empreinte du serveur, tapez `yes`. Saisissez ensuite le mot de passe `btssio`.
4. Une fois connecté, passez en super-utilisateur pour pouvoir administrer le serveur, en tapant la commande suivante puis le mot de passe root `btssio` :
   ```bash
   su
   ```
5. Le prompt passe de `btssio@SRV-FOG:~$` à `root@SRV-FOG:/home/btssio#`, vous êtes bien connecté en `root`.

> [!NOTE]
> Par défaut, Debian interdit la connexion SSH directement avec le compte `root` par mot de passe (pour des raisons de sécurité). C'est pour ça que l'on se connecte d'abord avec `btssio` puis que l'on passe en `root` avec `su`.

<details>
  <summary><strong>📸︲Connexion SSH depuis Windows</strong></summary>
  <img src="captures/2026-11-17 08_24_47-08_Ressources.docx - Word.png"/>
  <br>
  <img src="captures/2026-11-17 08_25_04-08_Ressources.docx - Word.png"/>
</details>
<details>
  <summary><strong>📸︲Connexion réussie et passage en root</strong></summary>
  <img src="captures/2026-11-17 08_25_25-08_Ressources.docx - Word.png"/>
</details>

Le serveur Debian 13 `SRV-FOG` est maintenant installé et prêt à accueillir le service de déploiement FOG.

---

**Esteban GUILLERMIN EGIDIO** | **BTS SIO SISR**
