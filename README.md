# 🚀 MFF Auto-Modder

A fully automated, 1-click build pipeline for injecting a Native Mod Menu into **Marvel Future Fight (MFF)**.

Instead of manually dumping `libil2cpp.so`, searching for RVAs, editing `Main.cpp`, and rebuilding via Gradle, this tool automates the entire process. Just drop the game's APK, click **Start Build**, and get a fully signed, modded APK.

---

## ✨ Features

- **1-Click Build Pipeline:** Extracts, dumps, patches, compiles, injects, and signs the APK automatically.
- **Dynamic RVA Resolver:** Uses `Il2CppDumper` to read `dump.cs` and automatically finds the exact memory offsets (RVAs) for all **10 required hooks**. No more manual updates when the game updates!
- **Strict Class Context Tracking:** Ensures the script grabs the correct function (e.g., `SkillManager.UseSkill` instead of `AI.UseSkill`).
- **Automated Native Build:** Triggers Gradle `clean`, `generateMenuDexDebug`, and `assembleDebug` to compile the `.so` file.
- **Stale Build Detection:** Verifies the compiled `.so` actually contains the new `hooked_UpdateHP` and `hooked_IsDodge` strings — refuses to package a stale binary.
- **Auto-Injection & Signing:** Safely replaces the `assets/tphlib` inside the APK and signs it with v2 & v3 signatures.
- **Modern Cyberpunk UI:** A sleek PySide6 interface with a dark theme.

---

## 🛠️ Prerequisites

To use the source code or compile the `.exe` yourself, you need:
1. **Python 3.10+** installed on your PC.
2. **PySide6** (`pip install PySide6`).
3. **PyInstaller** (`pip install pyinstaller`) if you want to build the `.exe`.
4. **Il2CppDumper** (Included in the config paths).
5. **Android SDK & NDK** (For Gradle compilation).
6. A **Debug Keystore** (`debug.keystore`) to sign the final APK.

---

## 🚀 How to Use (For End Users)

1. Download the latest `MFF_Auto_Modder.exe` from the **Releases** tab.
2. Extract your clean, unmodified MFF APK (e.g., from APKPure).
3. Open the tool and **drag your clean APK** into the drop zone.
4. Verify the paths in the **Configuration** section (ensure they point to your local SDK, NDK, and `Main.cpp`).
5. Click **🚀 Start Build**.
6. Once finished, the modded APK will be saved in your output folder (default: `MODDED_TPH.apk`).
7. Install the APK on your rooted/emulated device.

---

## ⚙️ How it Works (Under the Hood)

The build pipeline follows these exact steps:

1. **Backup:** Copies your original APK to a `backups/` folder to prevent accidental overwrites.
2. **Extract:** Unzips `libil2cpp.so` and `global-metadata.dat` from the APK.
3. **Dump:** Runs `Il2CppDumper.exe` to generate a `dump.cs` file.
4. **Parse RVAs:** Scans the `dump.cs` line-by-line to find the correct RVAs for **all 10 hooks**:

   | # | Class / Function | Purpose |
   |---|------------------|---------|
   | 1 | `AI::IsMyPlayer` | Player identity check (helper) |
   | 2 | `AI::HitDamage_Internal` | Damage in/out + God Mode + Defense |
   | 3 | `AI::UpdateHP` | **Real death trigger** — God Mode safety net |
   | 4 | `AI::GetSpeed` | Speed Multiplier (×5 with God Mode) |
   | 5 | `AI::IsDodge` | **Force dodge** (God Mode) |
   | 6 | `ClickSkill::UpdateSkillCooltime` | UI Cooldown Spoof |
   | 7 | `SkillManager::UseSkill` | Engine Cooldown Spoof |
   | 8 | `SkillManager::IsCooltimeRunning` | Cooldown Check |
   | 9 | `SkillManager::IsCooltimeRunningWithSkillId` | Cooldown Check by ID |
   | 10 | `SkillManager::SetSkillCoolTime` | Cooldown Timer |

5. **Patch:** Uses regex to replace the old RVAs inside `Main.cpp` with the freshly parsed ones.
6. **Compile:** Runs `gradlew clean`, `generateMenuDexDebug`, and `assembleDebug`.
7. **Verify `.so`:** Checks the compiled `.so` for expected strings (`hooked_UpdateHP`, `hooked_IsDodge`, `All hooks installed`) — aborts if a stale build is detected.
8. **Inject:** Extracts the newly compiled `libShadow.so` from the Gradle build output and zips it into `assets/tphlib` inside the original APK.
9. **Sign:** Uses `apksigner` to sign the APK with v2 and v3 schemes, making it ready for installation.

---

## 🎮 In-Game Features (Menu)

The mod menu exposes **3 simple controls**:

| Feature | Type | Range | Effect |
|---------|------|-------|--------|
| **Damage Multiplier** | Slider | 1–1000 | Multiplies outgoing damage |
| **Defense Multiplier** | Slider | 1–1000 | Divides incoming damage (min 1) |
| **God Mode (Speed x5 + No CD + Dodge)** | Toggle | ON/OFF | Bundles 5 effects (see below) |

### God Mode — Bundled Effects

When God Mode is **ON**, all five of these activate automatically:

1. 🛡️ **Invincibility** — Incoming damage blocked entirely in `HitDamage_Internal`
2. ❤️ **HP Safety Fix** — `UpdateHP` forces `HP ≥ 1`, even against special "die" packets
3. ⚔️ **One-Shot Enemies** — Outgoing damage forced to `MAX_SAFE_DAMAGE`
4. 💨 **Speed ×5** — `GetSpeed` return value multiplied by 5
5. ⏳ **No Cooldown** — All 5 cooldown hooks fire (UI + engine + memory spoof)
6. 🥷 **Force Dodge** — `IsDodge` returns `true`, attacks visually miss

When God Mode is **OFF**, all features revert to normal (speed ×1, cooldowns work, no dodge).

---

## 🧩 RVA Auto-Fetch Patterns

The script matches these lines inside `Main.cpp` via regex:

```cpp
// Resolver (single line)
get_IsMyPlayer = (t_AIFn) KittyMemory::getAbsoluteAddress("libil2cpp.so", 0x????????, 0);

// Hook registration (9 lines)
HOOK_LIB("libil2cpp.so", "0x????????", hooked_HitDamage_Internal,        old_HitDamage_Internal);
HOOK_LIB("libil2cpp.so", "0x????????", hooked_UpdateHP,                  old_UpdateHP);
HOOK_LIB("libil2cpp.so", "0x????????", hooked_GetSpeed,                  old_GetSpeed);
HOOK_LIB("libil2cpp.so", "0x????????", hooked_IsDodge,                   old_IsDodge);
HOOK_LIB("libil2cpp.so", "0x????????", hooked_UpdateSkillCooltime,       old_UpdateSkillCooltime);
HOOK_LIB("libil2cpp.so", "0x????????", hooked_SmUseSkill,                old_SmUseSkill);
HOOK_LIB("libil2cpp.so", "0x????????", hooked_IsCooltimeRunning,         old_IsCooltimeRunning);
HOOK_LIB("libil2cpp.so", "0x????????", hooked_IsCooltimeRunningWithSkillId, old_IsCooltimeRunningWithSkillId);
HOOK_LIB("libil2cpp.so", "0x????????", hooked_SetSkillCoolTime,          old_SetSkillCoolTime);
```

If any pattern is missing (0 matches) or matches more than once, the script skips it and warns. If **none** are replaced, the build aborts with an error so you know `Main.cpp` needs updating.

---

## 📦 Building the EXE from Source

If you want to compile the Python script into a standalone `.exe`:

1. Clone this repository.
2. Open CMD in the project folder.
3. Run the PyInstaller command using the provided `.spec` file:
   ```cmd
   pyinstaller --noconfirm MFF_Auto_Modder.spec
   ```
4. Find your `.exe` inside the `dist/` folder. *(Note: The `.spec` file excludes heavy Qt modules, keeping the `.exe` under 45MB).*

---

## 🩺 Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `[!] UpdateHP: NOT FOUND` during RVA parse | `dump.cs` doesn't contain the function (game version mismatch) | Verify `dump.cs` was generated from the current game APK |
| `[!] Warning: could not find expected strings in .so: hooked_UpdateHP` | Gradle did not rebuild the `.so` (stale cache) | Re-run build, or delete `app/build/intermediates/cxx` and `app/build/intermediates/ndkBuild` |
| God Mode works, but Dodge doesn't force miss | Some bosses have hit-lock mechanics | Dodge may not visually show against scripted attacks, but `UpdateHP` still guarantees HP ≥ 1 |
| Speed ×5 feels too fast / clips through walls | Movement multiplier too aggressive | Change `GOD_MODE_SPEED_MULTIPLIER` constant in `Main.cpp` from `5` to `3` |
| Game crashes on launch | Anti-cheat detected the modified `assets/tphlib` | Ensure you're using the "No-Repack" workflow and the original `classes.dex` is untouched |

---

## ⚠️ Disclaimer & Legal Notice

- **Educational Purposes Only:** This tool is developed for educational and research purposes. Modifying game files may violate Netmarble's Terms of Service.
- **Ban Risk:** Using mods in Marvel Future Fight can result in account bans. **Use a secondary account.**
- **No Liability:** The developer is not responsible for any account suspensions, data loss, or damages resulting from the use of this tool.
- **No Game Files:** This repository does **not** distribute the game's APK, `.so` files, or any copyrighted assets. You must provide your own clean APK.

---

## 🤝 Acknowledgments

- **Il2CppDumper:** Perfare / AndnixSH
- **LGL Mod Menu:** LGL Team
- **PySide6:** Qt for Python
```

---

## Summary of Changes

| Section | Change |
|---------|--------|
| **Features** | Added "Stale Build Detection" bullet |
| **How it Works — Step 4** | Expanded from 8 hooks to **10 hooks** as a table |
| **How it Works — New Step 7** | Added verification step (`.so` string check) before injection |
| **New Section: In-Game Features** | Documents the **3 menu items** and **God Mode bundled effects** |
| **New Section: RVA Auto-Fetch Patterns** | Shows the 10 regex-matching lines the script expects |
| **New Section: Troubleshooting** | Table of common build/runtime issues and fixes |
| **Prerequisites** | No changes (still accurate) |
| **Build EXE** | No changes (still accurate) |
| **Disclaimer** | No changes (still accurate) |
| **Acknowledgments** | No changes (still accurate) |

---

## Key Things Reflected

1. ✅ **10 hooks total** — `UpdateHP` and `IsDodge` added to the parse list
2. ✅ **God Mode bundles 5 effects** — invincibility + safety fix + speed ×5 + no CD + dodge
3. ✅ **3 menu items** — Damage, Defense, God Mode (bundle)
4. ✅ **Safety fix documented** — `HP ≥ 1` guarantee via `UpdateHP`
5. ✅ **Stale build detection** — the `verify_so()` step in the pipeline
6. ✅ **RVA auto-fetch patterns** — exact lines the script looks for
7. ✅ **Troubleshooting section** — covers the most common issues (missing RVA, stale `.so`, speed clipping, anti-cheat crash)