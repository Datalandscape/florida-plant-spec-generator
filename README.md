# Florida G&S 2022 Spec Generator

## Files

- `index.html` — website interface and specification logic
- `plants.xlsx` — editable plant database

## Publish with GitHub Pages

1. Create a public GitHub repository.
2. Upload `index.html` and `plants.xlsx` to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**.
5. Choose the `main` branch and `/root`.
6. Save and open the GitHub Pages address.

## Update plant data

1. Edit `plants.xlsx`.
2. Keep the first worksheet and these column headers:
   - `code`
   - `scientific`
   - `common`
   - `category`
   - `matrix`
3. Valid category values:
   - `tree`
   - `palm`
   - `shrub`
   - `groundcover`
4. Replace the existing `plants.xlsx` in GitHub and commit the change.
5. Refresh the website. The page uses a cache-busting request, so it fetches the latest Excel file.

## Important

Opening `index.html` by double-clicking it may be blocked by browser file-access security.
Use GitHub Pages or a local web server for testing.

Example local server:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```
