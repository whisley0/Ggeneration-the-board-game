# Extracting Sprites and Effects from SD Gundam G Generation Overworld ISO

This guide walks you through how to **extract sprite images and effects** from the *SD Gundam G Generation Overworld* PSP ISO so you can reuse them in your **battle scene animations** (e.g., for PC or mobile games).

---

## 1. What You’ll Get

By following this guide, you should be able to pull:

- **Pawn / Mobile Suit sprites** (frames for MS units).  
- **Effects** (beams, explosions, hits, aura, weapon effects).  
- Possibly **backgrounds** and **UI elements** used in battle scenes.

You will **not** necessarily get video files; this process focuses on **image‑like assets** embedded in the game data.

---

## 2. Prerequisites (Windows)

You’ll need these tools:

- **7‑Zip** (https://www.7-zip.org)  
  - To open and extract the `.iso` file.  
- **Game Extractor** (Java‑based archive tool)  
  - From: https://www.watto.org/game_extractor.html  
  - Supports many console‑style archives and can detect image formats.  
- **Java** (if you don’t already have it)  
  - Required to run Game Extractor.  
- Optional:  
  - **IrfanView** or **Paint.NET**  
  - To open unknown image files by renaming extensions.

---

## 3. Step 1: Extract the ISO Contents

1. **Mount or extract the ISO**  
   - Right‑click `SD_Gundam_G_Generation_Overworld.iso` → **7-Zip → Open archive**.  
   - You’ll see a folder like `PSP_GAME`.  
2. **Extract PSP_GAME**  
   - Right‑click `PSP_GAME` → **Extract Here** (or to a folder such as `ggen_overworld_iso/`).  
   - Result:
     - `ggen_overworld_iso/PSP_GAME/USRDIR/`  
     - This is where most of the game data lives.

---

## 4. Step 2: Open the Data Archive with Game Extractor

1. **Launch Game Extractor**  
   - Open the `Game Extractor` application (Java desktop app).  
2. **Open the main data archive**  
   - Click **File → Open**.  
   - Navigate to:
     - `ggen_overworld_iso/PSP_GAME/USRDIR/`  
   - Look for files like:
     - `data.dat`, `dat0.dat`, `battle.dat`, `anim.dat`, `char.dat`, `eff.dat`, `img.dat`, etc.  
   - These are container archives that hold the sprites and effects.  
3. **Open the first candidate**  
   - Try `data.dat` first; if it opens and shows a file tree, that’s likely the right one.  
   - If not, try `dat0.dat`, `battle.dat`, etc.

---

## 5. Step 3: Extract All Image‑Like Files

1. **Extract files to a folder**  
   - In Game Extractor, select the entire archive (or a big folder inside).  
   - Click **Extract All**.  
   - Choose a destination such as:
     - `ggen_overworld_assets/unsorted/`  
2. **Look for potential sprites and effects**  
   After extraction, open `ggen_overworld_assets/unsorted/` and:
   - Sort by **file type** and **size**.  
   - Look for files with:
     - `.png`, `.bmp`, `.tga`, `.dds`, or **no extension**.  

---

## 6. Step 4: Identify Sprites and Effects

### 6.1 Sprite Sheets

Sprites are usually stored as **sprite sheets** (multiple frames in one large image). Look for:

- Files with names like:
  - `ms_001`, `char_01`, `battle_01`, `atk_00`, `dsp_001`, `eff_001`, etc.  
- Large images with repeated patterns or multiple poses of the same unit.

Open them in an image viewer; if you see several Mobile Suits or poses in one image, that’s a **sprite sheet**.

### 6.2 Effects

Effects include:

- Explosions  
- Beams / lasers  
- Hits / flashes  
- Auras / shields  

Look for:

- Files with `eff`, `exp`, `beam`, `atk`, `hit`, `laser`, `aura` in the name.  
- Small, repeated tiles that look like impact or energy effects.

If the file has **no extension**, try:

- Renaming `unknown_001` → `unknown_001.png` and opening it.  
- If it shows a sprite or effect tile, it’s likely an image; keep it.

---

## 7. Step 5: Organize the Assets

Create a clean folder structure for reuse:

```text
ggen_overworld_sprites/
├── ms_sprites/                     # Mobile Suit / pawn sprites
├── battle_effects/                 # explosions, beams, hits
├── backgrounds/                    # battle BGs
├── ui_battle/                      # UI elements used in battle
└── unsorted/                       # what you extracted at first
```

Now:

- Move **Mobile Suit / pawn sprites** → `ms_sprites/`.  
- Move **effect tiles** (explosions, beams, hits) → `battle_effects/`.  
- Move **battle backgrounds** → `backgrounds/`.  
- Move **UI elements used in battle** → `ui_battle/`.

---

## 8. Step 6: Verify and Clean Up

- Open a few representative files:
  - One MS sprite sheet.  
  - One effect sheet.  
  - One background image.  
- Confirm they match the **battle scenes** you remember from the game.  
- Delete obviously irrelevant files (logos, menus, text boxes) if you know they’re not battle‑related.

You can rename files for clarity:

- `ms_001_01.png` → `gundam_idle_01.png`  
- `eff_003_00.png` → `explosion_large_00.png`  

---

## 9. How to Use These in Your Battle Scene

Once you have the sprites and effects:

- **MS sprites**:
  - Split the sprite sheet into frames (crop each pose).  
  - Use them as **animations** in your battle scene (e.g., with `pygame`, React Native Canvas, or Flutter).  
- **Effects**:
  - Overlay them on top of the MS during attacks:
    - Beam from attacker → hit marker on defender → explosion effect.  
- **Backgrounds**:
  - Use them as static or parallax backgrounds behind the MS.

If you later write a **JSON animation descriptor** (e.g., “beam at frame 10, hit at frame 12”), these sprites and effects can be plugged directly into your battle engine.

---

## 10. Optional: Semi‑Automate with a Script

If you want to avoid manual sorting, you can write a small **Python script** that:

- Scans the unsorted folder.  
- Copies all `.png`, `.bmp`, etc. files into categorized folders.  
- Optionally renames files based on keywords (`eff`, `exp`, `atk`).

Example idea:

```python
import os
import shutil

categories = {
    "ms_sprites": ["ms_", "char_", "dsp_"],
    "battle_effects": ["eff_", "exp_", "atk_", "beam_"],
    "backgrounds": ["bg_", "battle_bg_"],
    "ui_battle": ["ui_"],
}

for category, keywords in categories.items():
    dest = f"ggen_overworld_sprites/{category}/"
    os.makedirs(dest, exist_ok=True)
    for f in os.listdir("unsorted/"):
        if any(k in f.lower() for k in keywords):
            shutil.copy(f"unsorted/{f}", dest)
```

You can extend this script as your asset library grows.

---

This guide gives you a **repeatable workflow** to extract usable sprites and effects from the *G Generation Overworld* ISO and plug them into your own battle‑scene engine.