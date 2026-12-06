# Eurobiznes CV

Classical computer vision system for recognizing gameplay elements and events from video recordings of **Eurobiznes** (the Polish version of Monopoly).

> See [TODO.md](TODO.md) for the full Grade 3.0 checklist and optional Grade 4.0 extensions.

## Project Structure

```text
Eurobiznes_CV/
├── src/
│   ├── board/              # Board corner detection, perspective warp & 40-field geometry
│   │   ├── detector.py
│   │   └── layout.py
│   ├── elements/           # Classical CV detectors for physical game elements
│   │   ├── pawns.py        # Colored player pawns
│   │   ├── dice.py         # Six-sided white dice (+ optional pip counting)
│   │   └── cards.py        # Blue and red chance cards
│   ├── tracking/           # Movement tracking (algorithm distinct from detection)
│   │   └── tracker.py
│   ├── events/             # [Optional - Grade 4] Gameplay event detection & evaluation
│   │   ├── detector.py     # Dice roll / pawn move event triggers
│   │   └── evaluate.py     # Precision, recall, F1 vs. ground-truth CSV
│   └── visualization/      # Annotated video rendering & intermediate debug frames
│       └── overlay.py
├── data/
│   ├── videos/             # Local video clips (easy/, medium/, difficult/) — gitignored
│   └── annotations/        # [Optional - Grade 4] Ground-truth event CSV files
├── outputs/
│   ├── videos/             # Annotated output videos — gitignored
│   ├── debug_frames/       # Intermediate CV processing steps for the report — gitignored
│   └── predictions/        # Predicted event CSVs — gitignored
├── report/                 # Final report (.pdf/.html), figures & presentation slides
├── main.py                 # Main entry point
├── pyproject.toml          # Project metadata & dependencies
└── TODO.md                 # Project roadmap (Grade 3 & optional Grade 4)
```
