# GFS Chartink Dashboard

This repository package runs two public Chartink saved screeners:

- **GFSSTOCKS** — https://chartink.com/screener/gfswithsector
- **SECTORINDICES** — https://chartink.com/screener/gfs-60610539

## Files

- `gfs_dashboard.py` — opens the saved screeners in a headless browser and captures Chartink's screener response.
- `requirements.txt` — Python dependencies.
- `.github/workflows/gfs-refresh.yml` — scheduled GitHub Actions workflow.
- `README.md` — this guide.

## Run in GitHub

1. Extract this ZIP.
2. Upload the files into your GitHub repository, preserving the `.github/workflows/` folder structure.
3. Commit the files to the repository's default branch.
4. Open **Actions** in GitHub and select **Refresh GFS Chartink Dashboard**.
5. Select **Run workflow** for a manual test.
6. When successful, open the workflow run and download the `gfs-dashboard-latest` artifact.

The workflow is scheduled on weekdays during the Indian market session. GitHub Actions may delay scheduled runs, and public-site automation can occasionally be blocked or changed by Chartink.

## Important notes

- The script reads only the two Chartink screener URLs above. It does not place orders or connect to a broker.
- The Excel workbook includes a dashboard sheet, a stock sheet, an index sheet, and raw-response sheets.
- The stock display includes Volume; the sector-index display omits Volume.
- RSI values are mapped from the fields returned by Chartink. If Chartink returns different field names, the raw sheets and JSON retain the original fields so the mapping can be adjusted without guessing.
- This package does not bypass login, CAPTCHA, or other access controls. It relies on the public saved screeners being accessible.
