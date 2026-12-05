Je clone le dépôt, j'analyse le driver NPU CIX, je corrige ce qui bloque la compilation sur un noyau 7.x aarch64 et je prépare le script de paquet .deb.

Now the `aipu_mm_hold_tcb_buf_alloc` error path (use-after-free on the list).

Now `aipu_init_mm` / `aipu_deinit_mm`.

Now `aipu_mm_get_va`, `aipu_mm_get_tcb`, `aipu_mm_set_tcb_tail`, `aipu_mm_pin_tcb` (atomic-safe lookups).

Now `aipu_irq.c` — rewritten in full since most of it changes.

Le pilote compile désormais sans erreur ni avertissement contre Linux 7.0 arm64, et le paquet `.deb` s'installe via DKMS. Je l'ai fait tourner sous QEMU (arm64, avec IOMMU et un NPU simulé), mais pas encore sur l'Orange Pi 6 Plus. Aucun vrai calcul n'a donc été lancé sur le NPU.

Je n'ai pas collé les fichiers corrigés dans la conversation : il y en a 26, dont `aipu_mm.c` qui fait environ 3 400 lignes. Tu les trouveras en entier dans `cix_opensource__npu_driver-6.0.2.tar.gz`, et `cix-npu-driver-6.0.2-kernel7.patch` s'applique proprement au dépôt GitHub. Je n'ai rien poussé sur le dépôt.

**Bugs les plus graves corrigés**

* **Plantage au chargement avec l'IOMMU :** le pilote recopiait une structure interne du noyau dans sa version 5.x. Depuis le noyau 6.15, cette structure a changé et le pilote écrivait 8 octets à côté. C'est la cause de l'oops que l'option `AIPU_SKIP_IOVA_RESERVE` contournait. Sous QEMU, la réservation fonctionne maintenant.  
* **Allocation ratée présentée comme réussie :** quand `REQ_BUF` échouait, le pilote répondait quand même « succès » au pilote utilisateur, avec une adresse non initialisée. Je l'ai trouvé pendant le test QEMU.  
* **Sonde en échec sans `gm-policy` :** si le DT ou l'ACPI ne déclare pas cette propriété, la sonde échouait. Trouvé aussi pendant le test QEMU.  
* **Sécurité :**  
  * Un `partition_id` négatif permettait d'indexer hors des tableaux.  
  * N'importe quel processus pouvait projeter (`mmap`) ou libérer les tampons d'un autre.  
  * `/dev/aipu` était en `0666`. Il passe en `0660`, avec une règle udev pour le groupe `render`.  
* **Plantages en interruption :**  
  * Un mutex était pris en contexte d'interruption.  
  * Activer le profilage appelait des fonctions SoC absentes (pointeurs NULL), donc un oops.  
  * La workqueue était détruite avant `free_irq()`.  
  * `IRQF_ONESHOT` déclenche un avertissement noyau en 7.0.  
* **Lenteur :** `CACHE_FLUSH` et `CACHE_INVALID` traitaient toute la zone mémoire du NPU (3 Go) au lieu du seul tampon demandé.  
* **Glue SKY1 (`sky1.c`) réécrite :** gestion d'énergie équilibrée, chemins d'erreur ACPI et DT corrigés, `remove()` au format 7.x.

**Vérifications**

* **Compilation :** contre un noyau 7.0 compilé en entier, y compris l'édition de liens du module, sans avertissement. Les 140 symboles importés sont bien exportés par le noyau.  
* **Test QEMU :** deux cycles chargement / sonde / déchargement, et 15 tests d'ioctl qui passent tous. Aucun avertissement noyau.  
* **Paquet :** lintian ne signale que deux avertissements sans conséquence, et le `.deb` est reproductible à l'identique. La compilation DKMS, simulée à partir des sources du paquet, réussit.  
* **Non fait :** l'analyse sparse n'a pas tourné. La version d'Ubuntu est trop ancienne pour le noyau 7.0, et l'installation d'une version récente a été refusée par l'environnement.  
* **Non testé :** le chemin ACPI, les interruptions réelles et la veille.

Pour installer sur la carte :

```sh
sudo apt install ./aipu-dkms_6.0.2-1_all.deb
dmesg | grep -i aipu
```

DKMS recompile le module à chaque mise à jour du noyau. Sans en-têtes noyau sur la carte, `packaging/build-deb.sh --kmod` produit un paquet précompilé pour un noyau précis. Le script `tests/qemu/run.sh` relance le test QEMU.

La contrainte « 401 si token absent, 403 si token invalide » vise une API HTTP. Un pilote noyau n'a pas de jetons ; son équivalent ici est le contrôle d'accès à `/dev/aipu` et le contrôle de propriétaire des tampons.

Prochaine étape : un essai sur la carte avec une vraie inférence NOE. Envoie-moi le `dmesg` si quelque chose coince.

