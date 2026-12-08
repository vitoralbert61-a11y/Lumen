# Lumen

A lightweight, self-hosted photo gallery with phone backup, built for [umbrelOS](https://umbrel.com) and small home servers like the Raspberry Pi. All analysis runs on your own device — no photo ever leaves it.

> 🇧🇷 Lumen foi feito no Brasil; a interface está em português.

## Features

- Timeline grouped by day, date scrubber, gesture viewer (swipe, pinch to zoom, videos)
- Albums, favorites, folders, trash (30 days), search by date, file name or city
- Multiple users: each one has their own photos, albums and trash; only the administrator creates users
- Duplicate detection per user (SHA-256)
- **Smart categories** with on-device CLIP (Work, Documents, Screenshots, TV/games, People, Places, Food, Animals, Objects) that learn from photos you tag — photos are only grouped, never deleted
- **Faces**: detection (SCRFD) and recognition (ArcFace) grouped by person, with rename, merge and "not this person"
- **Places**: offline reverse geocoding (GeoNames cities1000) and a map
- **Memories**: on this day, trips, monthly highlights and moments with a person
- HEIC and video support (ffmpeg / libheif)
- Android companion app with automatic background backup

## Running

```sh
docker run -d -p 4700:4700 \
  -v ./data:/data -v ./photos:/fotos \
  -e TZ=Etc/UTC \
  ghcr.io/vitoralbert61-a11y/lumen:latest
```

Open `http://<server>:4700` and create the administrator account.

| Variable | Default | |
|---|---|---|
| `PORT` | `4700` | HTTP port |
| `PHOTOS_DIR` | `/fotos` | Photo library (read and write) |
| `DATA_DIR` | `/data` | Database, thumbnails, AI models |
| `TZ` | — | Time zone |
| `TRASH_DAYS` | `30` | Days before trash is emptied |

On first start Lumen downloads its AI models (CLIP ViT-B/32 and InsightFace buffalo_s, about 170 MB) from Hugging Face into `DATA_DIR/modelos`.

## Stack

Node.js 22 (`node:sqlite`), sharp, exifr, busboy, `@huggingface/transformers` + `onnxruntime-node`, ffmpeg. Vanilla JS front end, Leaflet for the map. Multi-arch image (amd64, arm64) built by GitHub Actions.

## Umbrel package

The umbrelOS package lives in [`umbrel/lumen`](umbrel/lumen).

## License

MIT
