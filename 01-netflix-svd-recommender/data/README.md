# Dataset Setup — Netflix SVD Recommender

Raw rating files are excluded from Git via `.gitignore` due to size.

## Source
- **Dataset:** Netflix Prize Dataset (`combined_data_1.txt`, ~24.05M ratings across 4,499 movies and 470,758 customers)
- **Download Link:** [Google Drive Mirror](https://drive.google.com/file/d/1Q-ZWR0WevPfAAGQpp3UpBLRWDY3Txyhh/view?usp=sharing)

## Local Setup
1. Download `combined_data_1.txt`.
2. Place it inside this folder at:
   ```text
   01-netflix-svd-recommender/data/combined_data_1.txt
   ```
3. Run `netflix_svd_recommender.ipynb` from `01-netflix-svd-recommender/`.

## Format Notes
- Marker lines ending with `:` (e.g., `1:`) denote the `Movie_id` for subsequent `Cust_Id,Rating,Date` rows.
- The notebook reads columns `[0, 1]` (`Cust_Id`, `Rating`) directly via `pd.read_csv('data/combined_data_1.txt', ...)` and maps each `Movie_id` cleanly before filtering.
