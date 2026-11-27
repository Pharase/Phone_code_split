# Phone code split

Splits phone-collector notes on `//` and guesses a result code for each part by counting keywords per code.

## Run

```bash
pip install pandas openpyxl tqdm
cp .env.example .env        # set LEGACY_COLUMN_PREFIX if your export prefixes its column names
python main_code input.xlsx [output.xlsx]
```

Without arguments a file picker opens. Output: one row per note part with an `AutoResult` column
(`Error` when two codes tie; parts with no keyword match are dropped).
