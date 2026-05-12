# Hex‑Board Gundam‑Style Board Game (Vision + Mobile PC)

This document describes the design and architecture of a **hybrid board game** combining a **physical hex grid** with **PC/mobile visual recognition**, **battle scenes**, and **MS‑building mechanics**, inspired by SD Gundam G Generation Overworld.

---

## 1. Game Concept

- **Board**: fixed hexagonal grid (e.g., 7×7 or 9×9 hexes).
- **Pawns**:
  - 3 different physical pawn types.
  - All pawns share the same base color.
  - They are distinguished **only by orientation** (which side is facing forward).
- **MS (Mobile Suits)**:
  - Special units that can be **built** from workers on the board.
  - They appear in a later turn depending on their strength (build time).
- **Victory conditions**:
  - Eliminate all enemy pawns, or
  - Destroy the enemy **base**.

Every turn, the player can:
- Move **two pawns**, or
- Use **one pawn** to **build one MS** (from a team roster).

---

## 2. Game Rules Summary

### 2.1 Movement and Fighting

- Pawns move on the hex grid according to your movement rules (e.g., 1 or 2 hexes per move).
- When a pawn **enters the same hex** as an enemy pawn (or an adjacent hex, if you choose that rule), an **engagement** is triggered.
- The PC or mobile app:
  - Plays a **battle scene** (sprite‑based animation).
  - Computes **damage** using a simple combat system (attack vs defense + RNG).
  - Removes pawns from the board if HP reaches 0.

### 2.2 MS Building

- Certain pawns act as **builder / worker units** (either by type or flag).
- Each turn, the player can choose:
  - Move two pawns, or
  - Use one builder pawn to **build one MS** from the **team roster**.
- Each MS has:
  - A **strength** (HP/attack level).
  - A **build time** (number of turns until it appears on the board).
- When build time elapses, the MS:
  - Appears on the board (e.g., on the base hex or a designated spawn point).
  - Is tracked by the visual system just like a regular pawn.

### 2.3 Win Conditions

- **Win by elimination**:
  - One side has **0 pawns** on the board.
- **Win by base destruction**:
  - A special **base tile** loses all its HP.
- Game ends when either condition is met; the PC/mobile app declares the winner.

---

## 3. System Architecture Overview

The system is split into:

- **Physical board layer** (real table + pawns + MS).  
- **Camera + vision layer** (PC or mobile camera + object detection model).  
- **Game logic layer** (PC/mobile app handling moves, builds, battles, and win detection).  

High‑level flow:

1. Camera captures the board → vision system detects pawns / MS.
2. App maps detections to a **hex‑grid game state**.
3. User interacts with UI (PC / mobile) to:
   - Move pawns,
   - Build MS,
   - Trigger or confirm actions.
4. When pawns **engage**, the app:
   - Plays a **battle scene** (sprite animation).
   - Computes damage and updates board state.
5. App checks **win conditions** each turn.

---

## 4. Vision and Recognition System

### 4.1 Goal

Detect:
- Which hexes are occupied.
- What type of pawn (or MS) is on each hex.
- The **orientation** of each pawn (which side is facing).
- The position and status of the **base**.

### 4.2 Camera Setup

- Use a **fixed camera** (PC webcam or mounted phone) above the board.
- Stable lighting and minimal shadows.
- Optional:
  - Subtle markers at board corners for quick **perspective warp** to top‑down view.

### 4.3 Board Detection (Hex Grid)

- Use **OpenCV** (or similar) to:
  - Detect board outline (large quadrilateral).
  - Apply **perspective warp** to get a bird’s‑eye view.
  - Generate **hex centers** using axial or cube coordinate formulas.
- For MVP, assume a fixed grid size (e.g., 7×7 hexes).

### 4.4 Object Detection (YOLO / Mobile‑Friendly Model)

You can use:

- **YOLOv8‑n** (or tiny) trained on PC, then converted to **TFLite** (Android) / **Core ML** (iOS) for mobile.  
- Or **EfficientDet‑Lite** / **NanoDet** for very low‑latency mobile detection.

#### Classes to detect

Initially:

- `pawn_type1`
- `pawn_type2`
- `pawn_type3`
- `ms_type1` (e.g., Gundam‑like)
- `ms_type2`
- `base` (optional, for base‑health tracking)

#### Workflow

- Camera → frame → run object‑detection model.
- Model outputs:
  - Bounding box (`x1`, `y1`, `x2`, `y2`).
  - Class label (`pawn_type1`, `ms_type1`, etc.).
  - Confidence score.
- For each detection:
  - Compute center pixel `(cx, cy)`.
  - Map to nearest hex coordinate `(hx, hy)` using your hex‑grid logic.
  - Update board state: `board[hx][hy] = { "type": ..., "orientation": ??? }`.

### 4.5 Orientation / Pawn Type from Appearance

Since pawns are **same color but different shapes** and **orientation matters**, you have several options:

#### Option A: Orientation‑template matching (simple)

- For each pawn type, collect template images of key orientations (front, back, 45° turns).
- For each hex ROI:
  - Crop the pawn region.
  - Match against rotated templates using `cv2.matchTemplate`.
  - Choose the template with the highest correlation and infer orientation.

#### Option B: Marker‑based identification (robust)

- Put **tiny ArUco / QR‑style markers** on top of pawns.
- Use OpenCV’s `cv2.aruco` to detect:
  - Position (on which hex).
  - Rotation (which side is facing).
- This is very robust and easy to code but requires modifying the physical pawns.

#### Option C: Train YOLO to detect orientations (advanced)

- Label images of the same pawn type in several orientations:
  - `pawn_type1_front`, `pawn_type1_back`, `pawn_type1_side`, etc.
- Extend your class list and let the model classify orientation directly.

For MVP, **Option A or B** is recommended.

---

## 5. Game State Representation

The board is represented as a **2D hex grid** (in code):

```python
board = [
    [None] * cols for _ in range(rows)
]
```

Each cell holds:

```python
board[hx][hy] = {
    "type": "pawn_type1" or "ms_01" or "base",
    "side": "player1" or "player2",
    "hp": 3,
    "atk": 2,
    "defense": 1,
    "orientation": 0,  # e.g., angle in degrees
    "can_build": True  # if this pawn can build MS
}
```

You also maintain:

- A **MS build queue** (for delayed MS spawns):
  ```python
  ms_queue = [
      {
          "ms": ms_01,
          "player": "player1",
          "build_start_turn": 3,
          "build_time": 2,
      },
      ...
  ]
  ```
- A **team roster** (list of MS available for building):
  ```python
  team_roster = [
      {"id": "ms_01", "name": "Gundam", "strength": 3, "build_time": 2},
      {"id": "ms_02", "name": "Zaku",   "strength": 2, "build_time": 1},
      ...
  ]
  ```

---

## 6. Turn and Action Logic

Each turn:

1. **Detect the current board state** from vision.
2. The player can:
   - **Move two pawns**, or
   - **Use one pawn** to **build one MS** (if it can build and the MS is in the team roster).
3. **Commit actions**:
   - You can choose:
     - Fully automatic (immediately detect new state and apply moves).
     - Or confirmation‑based (mobile/PC UI asks “Confirm move/build?”).
4. After moves / builds:
   - Check for **engagements** (pawns in same hex or adjacent hex attack range).
   - For each engagement:
     - Trigger **battle scene**.
     - Run **combat system** (damage calculation).
     - Update board state.
5. Check **win conditions** (side elimination or base destroyed).

Example combat logic (MVP):

```python
def fight(attacker, defender):
    damage = attacker["atk"] - defender["defense"] + random.randint(-1, 1)
    defender["hp"] -= max(damage, 0)
    if defender["hp"] <= 0:
        return "attacker_wins"
    else:
        return "continue"
```

---

## 7. Battle Scene (Mobile / PC)

When two units engage:

- The PC / mobile app:
  - Loads **sprite images and effects** (possibly extracted from SD Gundam G Generation Overworld ISO).
  - Renders a **2D animation sequence** (e.g., 2–5 seconds):
    - Attacker Mobile Suit → beam / weapon effect → defender hit → explosion → damage text.
- This can be done in:
  - **PC**: Python + OpenCV + `pygame` / `arcade` / `kivy`.
  - **Mobile**: React Native + custom Canvas / `react-native-video` / `react-native-canvas`, or Flutter with custom painter.

The battle scene is **purely visual**; the **damage** is computed by the game logic, not the animation.

---

## 8. Build Mechanic Integration

### 8.1 Using a Pawn to Build

- Only pawns with `can_build: True` can trigger a build.
- When the player chooses **“Build MS”**:
  - UI shows a list of **team‑roster MS**.
  - Player selects one.
  - System:
    - Adds an entry to `ms_queue`.
    - May remove or keep the builder pawn on the board (configurable).

### 8.2 MS Appearance on Board

Each turn:

- For each item in `ms_queue`:
  - If `current_turn - build_start_turn >= ms["build_time"]`:
    - Place the MS on the board (e.g., base hex or chosen spawn point).
    - Remove it from `ms_queue`.

You can add UI feedback (e.g., a progress bar on the pawn or base tile) to show remaining build time.

---

## 9. User Interface (PC / Mobile)

Depending on your target platform:

### 9.1 PC‑only First (MVP)

- Use **Python + OpenCV + small UI** (Tkinter / Streamlit / web UI):
  - Show camera feed with overlaid hex grid and detected pawns.
  - Buttons for:
    - Move mode.
    - Build MS mode.
    - Undo / reset.
- Display a **turn log** and **win/loss screen**.

### 9.2 Mobile (React Native / Android / iOS)

- Use **React Native**:
  - One camera screen that:
    - Runs the vision model (TFLite on Android / Core ML on iOS).
    - Renders a **2D hex grid** on top of the camera feed.
  - Action UI:
    - Buttons for “Move pawns” / “Build MS”.
    - Dropdown for choosing MS from the team roster.
  - When a battle triggers:
    - Overlay a **battle scene** panel while the camera still streams the board.

---

## 10. Data and Save System

### 10.1 Game State Save Format

Save the **logical state**, not raw images:

Example JSON‑like structure:

```json
{
  "version": "1.0",
  "board_size":,[1][2]
  "turn": 5,
  "current_player": "player1",
  "board": [
    [{"type": "pawn_type1", "side": "player1", "hp": 3, "orientation": 0}, null, ...],
    ...
  ],
  "ms_queue": [
    {"ms_id": "ms_01", "player": "player1", "build_start_turn": 3, "build_time": 2}
  ],
  "team_roster": [
    {"id": "ms_01", "name": "Gundam", "strength": 3, "build_time": 2},
    ...
  ],
  "moves_history": [
    {"turn": 1, "player": "player1", "action": "move", "from":, "to": },[3][4]
    {"turn": 2, "player": "player2", "action": "build_ms", "ms_id": "ms_01", "builder": },[5]
    ...
  ]
}
```

### 10.2 Replay and Analysis

- You can **replay** a game by:
  - Resetting the board to initial state.
  - Applying each move in `moves_history` and replaying the battle scenes.
- This is useful for:
  - Debugging rule changes.
  - Sharing “highlight” games.

---

## 11. Camera Calibration and UX Considerations

### 11.1 Camera Setup Workflow

- On first run:
  - Ask the user to:
    - Center the board in the camera frame.
    - Confirm board corners / markers.
  - Compute the **homography** and hex‑grid parameters once.
- Save this as a **calibration profile**.

### 11.2 Real‑Time Feedback

- Draw **overlays** on the video feed:
  - Highlighted hexes that are occupied.
  - Tiny icons indicating pawn type and orientation.
- Show **confidence indicators**:
  - If detection confidence is low, show a warning or ask for confirmation.

This is common in chess‑board‑digitization mobile apps. [web:56][web:71]

---

## 12. Scalability and Future Extensions

Even for MVP, design the system to scale:

- **New MS types**:
  - Add a new class to the dataset and re‑train the vision model.
- **Orientation detection**:
  - Later, extend YOLO or marker logic to detect orientation implicitly.
- **Multiplayer**:
  - If you add network play:
    - Each side sends **move commands**, not raw images.
    - The receiver renders the board and battle scenes locally.

---

## 13. Recommended Technology Stack (MVP)

### PC‑side Vision + Logic (First MVP)

- **Language**: Python.
- **Vision**:
  - OpenCV for board detection and basic orientation.
  - YOLOv8 (Ultralytics) for object detection (pawns + MS).
- **UI**:
  - Simple web UI (FastAPI + HTML/JS) or desktop app (Tkinter / Pygame).

### Mobile (React Native / Android / iOS)

- **Framework**:
  - React Native (you can handle camera and UI).
- **Model**:
  - Convert YOLOv8 → ONNX → TFLite (Android) / Core ML (iOS).
- **Camera**:
  - Use `react‑native‑camera` or similar to stream to the model.
- **Game logic**:
  - Run in JS or a small native module.

---

This document captures the **rules**, **vision architecture**, **build + battle mechanics**, and **software layers** we’ve discussed so far. You can now extend it with your camera‑calibration code, YOLO‑training pipeline, and battle‑scene implementation.