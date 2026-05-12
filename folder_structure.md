Here’s a **minimal, engineer‑friendly folder structure + code layout** you can drop directly into your project (e.g., `hex-gundam-game/`). It matches the design we discussed.

```text
hex-gundam-game/
├── README.md                           # the design doc you already have
├── config/
│   ├── game_config.json                # global rules, team_roster, hex size
│   ├── classes.json                    # model classes (pawn_type1, ms_01, etc.)
│   └── calibration/                    # optional saved board calibrations
│       └── calib_7x13.json
├── vision/
│   ├── camera.py                       # camera control / video capture
│   ├── board_detection.py              # hex grid + perspective warp
│   ├── pawn_detection.py               # YOLO / model + orientation logic
│   └── utils/
│       ├── hex_grid.py                 # Hex axial/cube helpers
│       └── image_utils.py              # crops, template matching, etc.
├── game/
│   ├── state.py                        # Board class + state repr
│   ├── rules.py                        # move rules, build rules, engagements
│   ├── combat.py                       # fight(), damage, win conditions
│   ├── build_queue.py                  # MS build queue + spawn logic
│   └── save_load.py                    # JSON save/load of game state
├── battle/
│   ├── assets/
│   │   ├── ms_sprites/                 # extracted pawn/MS sprites
│   │   ├── effects/                    # beams, explosions, hits
│   │   └── backgrounds/                # battle BGs
│   ├── renderer.py                     # pure 2D battle animation (pygame)
│   └── scenes.py                       # battle scene definitions (attack/defend)
├── ui/
│   ├── pc/
│   │   ├── main_app.py                 # PC main loop (vision + UI)
│   │   ├── ui_components.py            # hex grid, overlay, buttons
│   │   └── web_ui/                     # optional FastAPI + HTML/JS
│   └── mobile/
│       ├── scripts/                    # scripts to generate TFLite/CoreML
│       └── assets/                     # mobile UI assets
├── models/
│   ├── yolov8/                         # training / weights (PC)
│   │   ├── data.yaml                   # training config
│   │   └── runs/                       # Ultralytics output
│   └── onnx_tflite/                    # exported ONNX → TFLite/CoreML
│       └── hex_pawns_ms.onnx
├── datasets/
│   ├── images/                         # raw images from camera
│   └── labels/                         # YOLO‑style labels (txt) or via Roboflow
├── scripts/
│   ├── train_yolo.py                   # train on datasets/
│   ├── export_to_onnx.py               # export best.pt → ONNX
│   └── run_vision_demo.py              # standalone demo: camera → board → view
└── tests/
    ├── test_board.py
    └── test_combat.py
```

***

### 1. Key files you should implement next

#### `vision/board_detection.py`

- `detect_hex_board(frame)` → `board_img, homography`  
- `generate_hex_centers(rows, cols, radius)` → list of `(hx, hy)` pixel centers.  
- `pixel_to_hex(x, y)` → nearest hex index.

#### `vision/pawn_detection.py`

- `load_model()` → YOLO or TFLite model.  
- `detect_pawns_and_ms(frame, hex_grid)` → `board[hx][hy] = {...}` dict.  
- `detect_orientation(roi)` → optional helper (templates / marker / model).

#### `game/state.py`

```python
class HexBoard:
    def __init__(self, rows, cols, config):
        self.rows = rows
        self.cols = cols
        self.board = [[None] * cols for _ in range(rows)]
        self.turn = 0
        self.current_player = "player1"
        self.ms_queue = []
```

#### `game/rules.py`

- `can_move(pawn)` → `True/False`  
- `can_build(pawn, ms_id)` → `True/False`  
- `get_engagements(board)` → list of `(attacker, defender, hex)`.

#### `game/combat.py`

- `fight(attacker, defender)` → outcome, updated HPs.  
- `check_win_condition(board)` → `winner` or `None`.

#### `game/build_queue.py`

- `advance_build_queue(board, turn)` → spawn MS when ready.  

#### `battle/renderer.py` (PC)

- `render_battle_scene(screen, attacker, defender, assets)` → runs 2–5 sec animation.  

***

### 2. Simple entry point (`scripts/run_vision_demo.py`)

```python
from vision.camera import Camera
from vision.board_detection import detect_hex_board, generate_hex_centers
from vision.pawn_detection import detect_pawns_and_ms
from game.state import HexBoard

def main():
    cam = Camera()
    board_size = (7, 13)
    hex_grid = generate_hex_centers(*board_size, hex_radius=30)

    board = HexBoard(*board_size)

    while True:
        frame = cam.read()
        board_img = detect_hex_board(frame)
        board_state = detect_pawns_and_ms(board_img, hex_grid)
        board.load_state(board_state)
        # Optional: show battle if engagements present
```

***

If you want, I can next:

- Generate the **minimal `config/game_config.json` schema**, or  
- Write **stubs for `vision/board_detection.py` and `vision/pawn_detection.py`** you can fill in later.

Which of those two would be most useful to you right now?