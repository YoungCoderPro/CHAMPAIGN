# Champaign-Urbana Bucket List

A comprehensive exploration tracker for every academic building on the UIUC campus, plus a shared bucket list for the year's adventures with Ariel and Abe.

## Features

- **Building Exploration**: Track your visits to all 84 campus buildings with ratings, photos, and study notes
- **Map View**: 3D map with pins color-coded by college, powered by MapLibre + OpenFreeMap
- **Study Reviews**: Detailed notes on noise, seating, outlets, crowd, comfort, and standout features
- **Bucket List**: Shared list of places, events, restaurants, bars, challenges, and adventures
- **Auto-save**: All changes persist automatically

## Usage

1. Open `champaign-urbana-bucket-list.html` in your web browser
2. Click buildings to log visits, add ratings, and write reviews
3. Use the Map tab to see locations and explore by college
4. Switch to Bucket List tab to add shared adventures

## Hosting

This is a single-file HTML app with embedded data. To host it:

- **GitHub Pages**: Push to `gh-pages` branch and enable Pages in repo settings
- **Netlify**: Drag and drop the HTML file
- **Vercel**: Same as Netlify
- **Local server**: `python3 -m http.server 8000`

## Data

All building data from UIUC Facilities Access Maps. Coordinates are approximate (by quad cluster).
