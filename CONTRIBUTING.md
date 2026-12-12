# Contributing

Thanks for your interest in this project! It is a personal data-analysis portfolio
piece, so the scope is intentionally small, but suggestions and fixes are welcome.

## Ways to help

- **Report a problem:** a wrong number, a broken chart, a dashboard error or a
  notebook that fails to run. Please open an issue using the *Bug report* template.
- **Suggest an idea:** a new angle on the data or a dashboard improvement. Open an
  issue using the *Feature request* template.
- **Send a fix:** open a pull request (see below).

## Working on the code

```bash
git clone https://github.com/deniz-atabey/bike-store-sales.git
cd bike-store-sales
pip install -r requirements.txt

python src/data_prep.py        # rebuild the cleaned data and print KPIs
streamlit run app/app.py       # run the dashboard locally
```

## Ground rules

1. **One source of truth.** All numbers come from `src/data_prep.py`. Don't
   hard-code figures in the notebook, the app or the README; compute them there.
2. **No trend claims.** The calendar in this dataset is templated (see the README),
   so changes must not introduce year-over-year growth conclusions.
3. **Keep the notebook executable.** If you change the analysis, re-run it with
   `jupyter nbconvert --to notebook --execute --inplace notebooks/bike_store_analysis.ipynb`.
4. **Keep pull requests focused.** One change per pull request, with a short
   description of what changed and why.

By taking part you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
