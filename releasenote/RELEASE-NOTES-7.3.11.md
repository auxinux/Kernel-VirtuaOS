# Noyau AuxiNux Virtua 7.3.11

**Basé sur :** Linux 7.3.11 (stable, kernel.org, publiée le 23 décembre 2026)
**Pour :** hôtes hyperviseur VirtuaOS sous Debian 13 (Trixie)
**Paquet :** `kernel-virtua` · dépôt APT `dep.auxinux.ca/VIRTUA`, suite `kernel`
**Remplace :** 7.3.8

---

## ⚠️ Pas de ZFS sur ce noyau

**Si cette machine utilise ZFS, ne passez pas à ce noyau pour l'instant.**

Ce noyau est compilé sans ZFS et le dépôt ne fournit encore qu'OpenZFS 2.4.4,
qui s'arrête à la série 7.2. Sur ce noyau, le module `zfs` ne peut donc pas
être compilé, et **`apt` ne signale pas d'échec** :

- les pools ZFS ne sont pas importés au démarrage ;
- une machine dont la racine est sur ZFS ne démarre pas sur ce noyau.

Pour rester sur la 7.2.11 (si elle est encore installée), à faire **avant**
toute mise à jour :

```bash
sudo apt-mark hold kernel-virtua
```

Le paquet `kernel-virtua` ne recommande pas `openzfs-zfs-dkms`. OpenZFS 2.4.5,
publiée le 3 décembre 2026, prend désormais en charge la série 7.3 : le support
ZFS reviendra dans une prochaine mise à jour, une fois cette version intégrée au
dépôt et validée.

---

## En bref

Mise à jour corrective de la série 7.3 : intègre les correctifs stables amont
7.3.9 à 7.3.11. La configuration est **strictement identique** à la 7.3.8 et
les réglages AuxiNux n'ont pas changé.

La série 7.4 est disponible séparément, pour essais uniquement, dans le canal de
test `kernel-dev`.

---

## Installation / mise à jour

Sur une machine sans ZFS uniquement :

```bash
sudo apt update
sudo apt install kernel-virtua
sudo reboot
```

Après redémarrage, vérifiez la version active :

```bash
uname -r
# doit afficher : 7.3.11-auxinux-virtua-amd64
```

**Retour en arrière possible.** La 7.3.8, la 7.3.3 et la 7.2.11 restent disponibles
dans le dépôt et, si elles étaient déjà présentes, installées sur
la machine (menu GRUB avancé). Une machine ZFS mise à jour par erreur peut
redémarrer dessus, puis bloquer le paquet avec `apt-mark hold` comme indiqué
plus haut.

---

## Licence

Ce noyau est distribué sous licence GPL-2.0-only. Le code source complet, la
configuration utilisée et les scripts de compilation sont disponibles sur
demande, conformément à la GPL-2.0 §3.
