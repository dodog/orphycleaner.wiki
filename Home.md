# OrphyCleaner – Help & Documentation

Version 2.1.0 · License AGPL-3.0-or-later · https://orphycleaner.mayday.sk · https://github.com/dodog/orphycleaner

## 📌 Overview
**OrphyCleaner** scans your home directory for config and data folders left behind by applications you no longer have installed. It sorts every folder into one of four categories and tells you **why** (the *Match* line), so you can decide what to keep and what to remove.

The app comes with a graphical interface where you can:
- Browse detected application folders and see their sizes.  
- See descriptions of packages from system and community sources.  
- Open a folder, move it to the Trash, or mark it as **Kept**.
- Export the list of orphaned folders.
- Adjust the ignore list, aliases and package manager in **Settings**.
- See why a folder was classified the way it was (Match line).

> ⚠️ OrphyCleaner is not 100% accurate. Check a folder (and back it up) before deleting it.

---

## 🗂️ The four categories

| Category | Meaning |
|---|---|
| **Installed** | The folder belongs to something installed. The Match line says what matched. |
| **Maybe Installed** | The folder name is only *part of* an installed package name (for example `firefox` inside `firefox-esr`). Check it before deleting. |
| **Orphaned** | Nothing matched. These are the only folders that can be deleted. |
| **Kept** | Folders you marked to keep. They are never offered for cleanup again. |

The *Orphaned* counter in the sidebar also shows the total size of those folders.

---

## 🔍 How scanning works

### What is scanned
- every folder directly inside `~/.config` and `~/.local/share`
- hidden folders directly in your home directory (`~/.something`, except `.config`, `.local`, `.var`)
- `~/snap/<name>` (Snap data)
- `~/.var/app/<app-id>` (Flatpak data)

Folders on the **ignore list** are skipped (see Settings below).

### How a folder is classified

1. an installed **package** with exactly that name
2. an installed **Snap**
3. an **executable** with that name in your `PATH`
4. an installed **Flatpak** app
5. an **AppImage** in `~/Applications`
6. a **desktop file** that uses that name (file name, `StartupWMClass` or the program in `Exec`)
7. the name is part of a desktop-file name
8. a **system directory** with that name (`/usr/share`, `/usr/lib`, `/opt`, `/etc`, …). It only counts if a package owns it, except in `/opt` and `/usr/local`, where manually installed software counts too. Leftovers that no package owns are ignored.
9. the name is part of an installed package name → **Maybe Installed**
10. otherwise → **Orphaned**

Notes:
- Launchers in `~/.local/share/applications` only count while the program they start still exists.
- If several partial matches exist, the shortest name is used, so results are always the same.
- `~/.var/app/<app-id>` is checked against the exact Flatpak app id, and `~/snap/<name>` against the exact snap name. If `flatpak list` or `snap list` fails, those folders count as **Installed** and are never offered for deletion.
- KDE's browser-integration stub folders in `~/.var/app` are skipped (they are recreated at every login).
- If an app's folder name differs from its package or command name, use an **alias** (for example `.audacity-data` → `audacity`).

---

## 📝 How descriptions are retrieved
Select a folder and press **Load Description**. OrphyCleaner builds name candidates from the folder name (and its alias) and asks, in this order:

1. your **package manager** (pacman, dpkg/APT or rpm/dnf)
2. the **package that owns the executable** with that name
3. **AUR** (only on pacman systems, through `yay` or `paru`)
4. **Snap** (`snap info`, if snap is installed)
5. **Flatpak** (`flatpak info` for installed apps, then `flatpak search`)

If nothing is found, it looks at apps *inside* the folder (for example `~/.mozilla/firefox` → Firefox), and finally at the closest installed package whose name contains the folder name. Folders of snap-installed apps ask Snap first.

The first valid description is shown in the right panel. If nothing is found you see *“Description not found”*.

---

## 💾 Files used and saved
OrphyCleaner follows the XDG folders. If you use the **Flatpak** version, the same files live under `~/.var/app/sk.mayday.OrphyCleaner/` (`data/` and `cache/`).

| File | Purpose |
|---|---|
| `~/.cache/orphycleaner/orphycleaner_pkg_cache.json` | Cache of descriptions. Delete it to force fresh lookups. |
| `~/.local/share/orphycleaner/kept_folders.txt` | Folders marked as **Kept**, one path per line. |
| `~/.local/share/orphycleaner/config.json` | Your ignored folders, aliases, and the built-in entries you switched off. Edited only through **Settings**. |
| `~/.local/share/orphycleaner/settings.json` | Window size and the chosen package manager. |

Details:
- Cache keys start with their source, for example `pacman:name`, `dpkg:name`, `rpm:name`, `owner:name`, `aur:name`, `snap:name`, `flatpak:name`.
- The cache has a version number. When a new OrphyCleaner version changes how lookups work, the old cache is discarded automatically.
- Folders in `kept_folders.txt` that no longer exist are dropped when the list is loaded.
- If `config.json` is damaged, OrphyCleaner moves it to `config.json.broken`, starts with defaults, and shows a message.

---

## ⚙️ Caching and negative results
- When a package is **not found** in a source, a `"<not found>"` placeholder is cached for that source and name, so the next lookup is fast.
- AUR lookups also wait a growing time (10 s up to 5 min) after a failed attempt, to avoid hammering the helper.
- To force a fresh check (for example after installing yay/paru or Flatpak), delete `~/.cache/orphycleaner/orphycleaner_pkg_cache.json`.

---

## 🛠️ Settings (menu → Settings, `Ctrl+,`)
Closing the dialog after a change **rescans automatically**.

- **Ignore list**
  - *Your ignored folders*: add a folder inside your home directory (type a path or use the folder button). The folder and everything in it is skipped.
  - *Built-in ignore list*: folders ignored by default (themes, fonts, icons, caches, Trash, `~/.pki`, …). Switch an entry off to have that folder scanned.
  - *Protected*: `~/.ssh`, `~/.gnupg`, `~/.password-store`, `~/.config/dconf`, `~/.local/share/keyrings`. Always ignored; this cannot be changed.
- **Aliases**
  - Some apps keep data in a folder whose name differs from the package or command. An alias maps a **folder name (exactly as on disk)** to a **package or command name**.
  - Built-in aliases can be switched off; your own aliases can be removed.
- **General**
  - *Package manager*: **Automatic** (detected) or force pacman, dpkg or rpm. Useful if more than one is installed.

---

## 🗑️ Cleaning workflow
1. Browse through detected folders.  
2. Select a folder and read the **Match** line. Use **Load Description** to learn what application it belonged to, and **Open Folder** to look inside.
3. Not sure, or want it left alone? Press **Keep**. The folder moves to **Kept** and is saved in `kept_folders.txt`. **Unkeep** moves it back.
4. Want it gone? Press **Delete** and confirm. Only **Orphaned** folders can be deleted.
   - The folder is moved to the **Trash** (`gio trash`).
   - If Trash is not available, the dialog says so and the folder is **permanently deleted**.
5. **Export List** saves the orphaned folders and their sizes to a text file.

Other helpers: the filter box (`Ctrl+F`) narrows the current list, and right-clicking a folder opens a menu with the same actions.

### Keyboard shortcuts
| Shortcut | Action |
|---|---|
| `Return` | Open the selected folder |
| `Delete` | Delete the selected (orphaned) folder |
| `Ctrl+F` | Focus the filter box |
| `F5` or `Ctrl+R` | Rescan |
| `Ctrl+,` | Settings |

---

## 📦 Requirements and supported systems
- Python 3.9+, PyGObject, GTK 4 and **libadwaita 1.5 or newer** (older versions exit with a message). Debian 12 and Ubuntu 22.04 are therefore not supported.
- Package managers: **pacman** (Arch, Manjaro, …), **dpkg** (Debian, Ubuntu, Mint, …), **rpm** (Fedora, openSUSE, …). If none is found, results are unreliable and the app warns you: do not delete anything based on them.
- Flatpak, Snap, AppImage (`~/Applications`) and desktop files are checked on every system.

### Installing
- **AUR**, **.deb** and **Flatpak** packages are provided; or run `python3 orphycleaner.py` from the source.

### Flatpak version
The Flatpak runs in a partial sandbox. To check what is installed it runs commands on the host through `flatpak-spawn` and reads the host's `/usr` and `/etc`. Your home directory is read-only. If the app cannot reach the host, it **refuses to scan** (the results would be wrong). Grant access with:

```
flatpak override --user --talk-name=org.freedesktop.Flatpak sk.mayday.OrphyCleaner
```

Because Flatpak hides other apps' `~/.var/app` folders from the sandbox, those are listed, measured and deleted on the host.

---

## ❓ FAQ

**Q: Why does description lookup take a few seconds sometimes?**  
Lookups call your package manager, AUR helper, Snap or Flatpak, which can be slow. Results are cached, so the second lookup is instant.

**Q: I see “Description not found”, but I know the package exists!**  
Make sure your package manager and, if needed, `yay`/`paru`, `snap` or `flatpak` are installed and in your `PATH`. A “not found” result is cached, so delete the cache file and try again.

**Q: A folder is Orphaned, but I still use the app.**  
Some apps name their folder differently from their package. Add an **alias** in Settings (folder name → package or command), or press **Keep**.

**Q: A folder is Installed, but I uninstalled the app long ago.**  
Read the Match line. Something with that name is still present (a package, a command, a desktop file, a Flatpak, …). Let me know and create an issue.

**Q: Why is a folder missing from the list?**  
It may be on the ignore list (built-in, yours, or protected), or inside a folder that is. Check **Settings → Ignore list**.

**Q: Can I get a deleted folder back?**  
If Trash was available, yes: restore it from the Trash. Otherwise the deletion was permanent, so back up important folders first.

**Q: What if I don’t want OrphyCleaner to remember my choices?**  
Delete the files you want to reset:
- `~/.cache/orphycleaner/orphycleaner_pkg_cache.json` (descriptions)
- `~/.local/share/orphycleaner/kept_folders.txt` (Kept folders)
- `~/.local/share/orphycleaner/config.json` (ignore list and aliases)
- `~/.local/share/orphycleaner/settings.json` (window size, package manager)

---
