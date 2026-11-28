# Multimedia Final Project — Movie Streaming Catalog

Final project for the Multimedia course at **Amirkabir University of Technology** (Computer Engineering): a Flask web application that catalogs movies by **delivery/streaming technology**.

## What it demonstrates

The catalog distinguishes how each title is delivered:

| Type | Meaning |
|---|---|
| `Local` | Served directly from the server's static files |
| `DASH` | Dynamic Adaptive Streaming over HTTP |
| `CDN + DASH` | DASH segments delivered through a CDN |
| `CDN + HLS` | HTTP Live Streaming delivered through a CDN |

`local-dash.py` uses **ffmpeg-python** to prepare adaptive-streaming content: it transcodes a source video into a multi-bitrate ladder (144p → 720p) and packages the DASH segments into `static/media/`.

## Project structure

```
app.py            Flask app: movie catalog data and routes (/, /movie/<id>)
local-dash.py     ffmpeg-based DASH content preparation (bitrate ladder)
templates/        index.html + per-movie detail pages
static/           media files and assets
requirements.txt  Python dependencies (Flask, ffmpeg-python, SQLAlchemy, ...)
```

## Getting started

```bash
pip install -r requirements.txt
python app.py
```

Then open `http://127.0.0.1:5000` in a browser.

## Notes

- Per-movie comment persistence is scaffolded in `app.py` but currently disabled (marked *not operable* in the code).
- Sample catalog data (titles, genres, summaries) is defined in `app.py`.
