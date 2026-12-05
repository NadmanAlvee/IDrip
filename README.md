# IDRip - Filename ID Extractor

A small, frontend-only page that extracts the part between the first and second underscores in dropped file names. It reads only each file's name; file contents are never opened or uploaded.

## Run it

Open `index.html` in a modern browser, then drag one or more files onto the drop zone. Each drop replaces the previous results. Files with a `YYYY-MM-DD-HH-MM-SS` timestamp in the filename are shown newest first; files without a recognized timestamp follow in drop order. Use the Copy button beside an ID to copy that ID, or use Clear to remove the current results.

## Deploy on GitHub Pages

1. Put `index.html` and `README.md` in the root of a GitHub repository and push the files.
2. In the repository, open **Settings > Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose the branch and `/ (root)` folder, then save.
4. Open the Pages URL shown there after the deployment completes.

# Example file names
1. BatchMatchID_2128504715316211712_2026-12-03-21-00-33.log
2. RoomID_577725408_2026-12-03-20-45-36.log
3. RoomID_577744863_2026-12-03-21-19-02.log
4. RoomID_577751290_2026-12-03-21-37-58.log
5. RoomID_577768018_2026-12-03-22-41-09.log
