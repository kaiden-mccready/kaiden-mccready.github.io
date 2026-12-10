# Putting the Cost of Denison's Tuition in Scale
 
This project looks at how Denison's cost (tuition, room, and board) has changed from the 1960's to 2026, compared against inflation, Ohio minimum wage, and median household income. In it, I argue that for most people, prices have gone up a significant margin over the past 40 years, even with a recent post-COVID dip in prices.

## Files
 
- Notebook: `college_costs.ipynb`
- Data: `college_costs.csv`, one row per year with Denison tuition, room + board, and total cost, plus CPI, inflation-adjusted costs, Ohio minimum wage, median household income, and income by quintile. The notebook also uses the images `catalogues.png`, `catalogue_example.png`, `manual_data_entry.png`, and `final_spreadsheet.png`.
 
## Where the data came from
 
I built the Denison cost dataset myself by scraping each course catalogue PDF from the Denison archives, then manually recording each year's costs into a Google Sheets spreadsheet. Years without a catalogue were filled in by averaging the surrounding years. The economic data (CPI, Ohio minimum wage, median income, income by quintile) came from FRED and the BLS, and the national college cost averages came from the Education Data Initiative. All of it was originally pasted into the same Google Sheet, then exported as a CSV. The catalogue PDFs themselves are not included (for filesize constraints).
 
## How to run it
 
The notebook just needs pandas, numpy, and matplotlib installed to run the notebook in Jupyter. Make sure each file still stays in the root FinalProject folder this README.md file is in, then run all cells. The scraping script is only shown in the notebook for reference. If you want to run it separately, it needs some more dependencies and a browser cookie and user-agent from your own Denison login. Shoot me an email if you want to test it out!
