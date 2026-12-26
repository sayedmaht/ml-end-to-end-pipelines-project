# Dataset Setup — CS:GO Round Winner Prediction

Raw CSV files are excluded from Git via `.gitignore` (`csgo.csv` is ~50 MB).

## Source
- **Dataset:** CS:GO Competitive Match Round Snapshots (`csgo.csv`, 122,410 rows x 97 columns)
- **Download Link:** [Google Drive Mirror](https://drive.google.com/file/d/1PMoa51-JvNZ_ar8ACQSw_6g9RJJd2LOQ/view?usp=sharing)

## Local Setup
1. Download `csgo.csv`.
2. Place it inside this folder at:
   ```text
   02-csgo-round-winner/data/csgo.csv
   ```
3. Run `csgo_round_winner.ipynb` from `02-csgo-round-winner/`.

## Schema Highlights
- **Features (96):** `time_left`, `ct_score`, `t_score`, `map`, `bomb_planted`, `ct_health`, `t_health`, `ct_armor`, `t_armor`, `ct_money`, `t_money`, `ct_helmets`, `t_helmets`, `ct_defuse_kits`, alive counts, grenade counts, and weapon inventories.
- **Target:** `round_winner` (`CT` or `T`).
