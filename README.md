# Leaf & Lore Book Recommender

A small web app for finding book recommendations from the Book-Crossing
catalog. It uses reader-rating similarity when enough shared ratings exist and
falls back to title and author similarity when they do not.

## Run locally

1. Install Python 3.10 or newer.
2. From this folder, install the dependency:

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Start the app:

   ```powershell
   python app.py
   ```

4. Open [http://127.0.0.1:8000](http://127.0.0.1:8000).

Keep `Books.csv` and `Ratings.csv` in this folder. The app loads them when it
starts; the first startup can take a little while because the rating file is
large. Book covers load from Open Library by ISBN; if an edition has no cover,
the app shows a designed placeholder instead. To use a different local port,
run `python app.py --port 8080`.

## Deploy to Netlify

The Netlify build serves the static frontend and uses a Node function for the
recommendation API. Connect this repository to Netlify; the `netlify.toml`
configuration publishes `static/` and bundles the two required CSV files with
the function. `Users.csv` is not needed.

To run the Node recommender tests, run `npm install` followed by `npm test`.
