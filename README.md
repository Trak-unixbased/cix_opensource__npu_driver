# Pilote Noyau NPU Open-Source pour CIX (`cix_opensource__npu_driver`)

## 1. Qu'est-ce que ce dépôt et à quoi sert ce projet ?

Ce dépôt héberge le **pilote noyau Linux (Kernel Mode Driver - KMD)** open-source destiné au processeur neuronal (**NPU** - *Neural Processing Unit* / **AIPU** - *Artificial Intelligence Processing Unit*) intégré aux SoC **CIX** (notamment les architectures **CIX P1 / Sky1 / CD8180 / CP8180**, basées sur l'architecture **Arm China Zhouyi V3**).

### Rôle et fonctionnalités principales
Le module noyau compilé à partir de ce dépôt (`aipu.ko` ou `armchina_npu.ko`) assure l'interface matérielle de bas niveau entre le système d'exploitation Linux et le NPU :
* **Exposition du périphérique :** Crée le nœud de caractère `/dev/aipu` dans l'espace utilisateur (*userspace*) afin de permettre aux runtimes d'inférence (tels que *CIX NOE UMD*, *ONNX Runtime* ou *Zhouyi SDK*) de communiquer avec le matériel.
* **Gestion de la mémoire et IOMMU :** Configure les espaces d'adressage virtuels (ASID), gère l'allocation de mémoire contiguë (**CMA** - *Contiguous Memory Allocator*) et pilote l'IOMMU dédiée à l'AIPU.
* **Ordonnancement des tâches (Job Scheduling) :** Reçoit les graphes de modèles compilés (`.cix`) depuis l'espace utilisateur, soumet les commandes aux cœurs NPU (typiquement 3 cœurs sur Sky1/P1) et gère les interruptions matérielles de fin d'exécution.
* **Gestion de l'alimentation et ACPI/Device Tree :** Initialise les domaines d'alimentation des cœurs NPU (`CRE0`, `CRE1`, `CRE2` via ACPI ou Device Tree) et gère leur mise en veille.

> **Note importante :** Ce dépôt fournit uniquement le **pilote noyau (KMD)**. Pour exécuter des modèles d'intelligence artificielle, il doit être couplé aux bibliothèques en espace utilisateur (**UMD** : `cix-noe-umd`, `libnoe`) ainsi qu'à des modèles compilés au format `.cix` via le compilateur *Compass NN*.

---

## 2. Prérequis

### Matériel et Firmware
* **Plateforme cible :** Carte ou mini-PC équipé d'un SoC CIX Sky1 / P1 (ex. *Radxa Orion O6*, *Orange Pi 6 Plus*, *Minisforum MS-R1*).
* **Architecture :** `aarch64` (ARM64).
* **Firmware UEFI / BIOS :** Un firmware UEFI à jour (ex. `edk2 1.2.1+` ou table ACPI/SSDT exposant le périphérique `CIXH4000` et les domaines `CRE0..2`) est indispensable pour charger le micrologiciel initial de l'AIPU au démarrage.

### Système et Logiciels
* **Système d'exploitation :** Distribution Linux ARM64 (Ubuntu 22.04 / 24.04 / 26.04 LTS, Debian, Armbian ou Yocto) avec un noyau Linux CIX (`6.6.x`, `6.18.x` ou `7.0.x`).
* **Outils de compilation :**
  * `build-essential` (`gcc`, `make`)
  * En-têtes du noyau Linux correspondant à la version en cours d'exécution (`linux-headers-$(uname -r)`) ou sources complètes du noyau configurées.
  * `git`, `bc`, `bison`, `flex`, `libssl-dev`, `dkms` (optionnel, recommandé pour la persistance lors des mises à jour du noyau).

Installation des dépendances sous Debian/Ubuntu :
```bash
sudo apt update
sudo apt install -y build-essential git dkms bc bison flex libssl-dev linux-headers-$(uname -r)
```

---

## 3. Installation et Compilation

### Étape 1 : Cloner le dépôt
```bash
git clone https://github.com/Trak-unixbased/cix_opensource__npu_driver.git
cd cix_opensource__npu_driver
```

### Étape 2 : Compilation du module noyau (Out-of-Tree)
Les scripts de construction d'origine du dépôt sont parfois conçus pour un environnement de build global (Android Soong / Yocto `npu.mk`) nécessitant des variables d'environnement spécifiques.

Se placer dans le répertoire contenant les sources du pilote (généralement `driver/` ou `armchina-npu/` selon l'arborescence de la branche) :

```bash
cd driver
```

Lancer la compilation en spécifiant l'architecture, le chemin vers les en-têtes du noyau et les drapeaux de la plateforme CIX Sky1 / Zhouyi V3 :

```bash
make -C /lib/modules/$(uname -r)/build M=$(pwd) \
  ARCH=arm64 \
  BUILD_TARGET_PLATFORM_KMD=sky1 \
  BUILD_AIPU_VERSION_KMD=v3 \
  CONFIG_SKY1=y \
  CONFIG_ARMCHINA_NPU_ARCH_V3=y \
  modules
```

*(Note : Si le `Makefile` local ne propage pas les variables d'environnement lors de la récursion `kbuild`, assurez-vous que `ccflags-y` inclut bien `-DCONFIG_SKY1 -DCONFIG_ARMCHINA_NPU_ARCH_V3 -DBUILD_ZHOUYI_V3` et les chemins `-I$(src)/armchina-npu/include`).*

### Étape 3 : Installation du module
Une fois le fichier `aipu.ko` généré :

```bash
sudo make -C /lib/modules/$(uname -r)/build M=$(pwd) modules_install
sudo depmod -a
```

---

## 4. Configuration du Système

Pour que le pilote fonctionne correctement, le noyau Linux doit réserver une zone de mémoire contiguë (**CMA**) suffisante pour les tampons d'entrée/sortie et les poids des réseaux de neurones.

### Paramètre noyau CMA
Ajoutez le paramètre `cma=` à la ligne de commande du noyau (dans `/etc/default/grub` sous `GRUB_CMDLINE_LINUX_DEFAULT`, ou dans `/boot/extlinux/extlinux.conf` / `systemd-boot` selon votre chargeur d'amorçage) :

* **Configuration standard (ex. Radxa Orion O6, Orange Pi 6 Plus) :**
  ```text
  cma=1G
  ```
  *(ou `cma=2G` selon la quantité de RAM disponible et la taille des modèles).*
* **Configuration spécifique (ex. Minisforum MS-R1) :**
  Sur certaines implémentations firmware/mémoire, une réservation supérieure ou égale à `1G` peut échouer (`CmaTotal=0`). Utilisez dans ce cas :
  ```text
  cma=640M
  ```

Mettez à jour la configuration du chargeur de démarrage (exemple avec GRUB) et redémarrez :
```bash
sudo update-grub
sudo reboot
```

---

## 5. Mise en œuvre et Vérification

### 1. Chargement du module
Si le module n'est pas chargé automatiquement au démarrage par `udev` / ACPI, chargez-le manuellement :
```bash
sudo modprobe aipu
```

Pour automatiser le chargement à chaque démarrage :
```bash
echo "aipu" | sudo tee /etc/modules-load.d/cix-npu.conf
```

### 2. Vérification des logs noyau (`dmesg`)
Vérifiez que les 3 cœurs NPU sont détectés, alimentés et que l'IOMMU/mémoire est initialisée sans erreur :
```bash
sudo dmesg | grep -iE "armchina|aipu"
```

**Sortie attendue :**
```text
armchina CIXH4000:00: sky1_npu_probe: NPU core num is 3
armchina CIXH4000:00: using ACPI NPU core device (CRE0)
armchina CIXH4000:00: CRE0 set to ACPI power state 0
armchina CIXH4000:00: AIPU KMD probe start...
armchina CIXH4000:00: AIPU is behind an IOMMU
armchina CIXH4000:00: init MEMORY region done
armchina CIXH4000:00: driver mem management is enabled
```

### 3. Vérification du périphérique et de la mémoire CMA
Confirmez la présence du nœud de périphérique et de l'allocation CMA :
```bash
ls -l /dev/aipu
grep CmaTotal /proc/meminfo
```
* `/dev/aipu` doit apparaître en tant que périphérique caractère (`crw-rw-rw-`).
* `CmaTotal` doit afficher une valeur non nulle (ex. `655360 kB` ou `1048576 kB`).

### 4. Permissions utilisateurs
Pour permettre aux utilisateurs non-root d'exécuter des inférences sur le NPU, créez une règle `udev` :
```bash
echo 'KERNEL=="aipu", MODE="0666"' | sudo tee /etc/udev/rules.d/99-cix-npu.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

### 5. Exécution d'une inférence (Espace Utilisateur)
Une fois le pilote opérationnel, installez les paquets de l'espace utilisateur fournis par le SDK CIX (`cix-noe-umd`, `cix-npu-onnxruntime` ou la bibliothèque Python `libnoe`) et lancez un test d'inférence avec un graphe compilé `.cix` (par exemple *MobileNetV2 INT8*) via l'utilitaire de test NOE (`aipu_test` ou votre application Python/C++).

---

## 6. Dépannage courant

* **`CmaTotal: 0 kB` dans `/proc/meminfo` :** La plage mémoire demandée par `cma=` est trop grande ou entre en conflit avec la carte mémoire du firmware UEFI. Réduisez la valeur (ex. passez de `2G` à `1G` ou `640M`).
* **Absence de `/dev/aipu` après `modprobe aipu` :**
  1. Vérifiez que le module a bien été compilé avec les drapeaux `CONFIG_SKY1` et `CONFIG_ARMCHINA_NPU_ARCH_V3`. Sans eux, le pilote se charge mais aucune fonction d'initialisation matérielle (`probe`) n'est enregistrée.
  2. Vérifiez que votre BIOS/UEFI expose bien le périphérique ACPI `CIXH4000` (`ls /sys/bus/acpi/devices/`).
* **Erreur `[UMD ERR] schedule job [fail]` :** Le micrologiciel (firmware) du NPU n'a pas été chargé par l'UEFI lors du démarrage à froid, ou la version du pilote noyau (KMD) est incompatible avec la version de la bibliothèque espace utilisateur (UMD). Assurez-vous d'aligner les versions KMD et UMD du même SDK CIX.

CIXTECH NPU open-source driver for kernel 7 and above 
