# Obscure Systems Games DB for MiSTer - Bally Astrocade

**Public testing release.** Game files are hosted in the OSGDB Internet Archive item and installed through MiSTer Downloader.

104 verified cartridge images from the current [MAME catalog](https://github.com/mamedev/mame/blob/master/hash/astrocde.xml) and [Bally Alley ROM collection](https://ballyalley.com/emulation/cart_images/cart_images.html). The candidate consists of 56 original files and 48 newly sourced files. The 23 cartridge entries flagged unsupported or expansion-dependent are held for review because the [MiSTer core](https://github.com/MiSTer-devel/Astrocade_MiSTer) has no cartridge expansion support. ICBM Attack and its prototype use two separate analog paddle inputs; the Missile Attack modification supports a normal controller. All ROM bytes were verified against MAME; physical gameplay testing remains pending. The firmware duplicate is held separately.

### Installation

```ini
[ajgowans/osgdb-ballyastrocade]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-ballyastrocade/db/db.json.zip
```
