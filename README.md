# Face Detection & Recognition Web Application

A real-time face detection and recognition system with a web interface — built with Python, OpenCV, and Flask. This was the project that got me into data and analytics work in the first place.

## Overview

The app detects faces from image input in real time and identifies users through a trained recognition model, all served through a simple Flask-based web interface for upload and result display.

## Features

- Real-time face detection using OpenCV
- Face recognition for user identification from image input
- Age and gender prediction using pretrained Caffe models
- Flask web interface for image upload and processing
- Displays recognition results back to the user through the browser

## Tools Used

Python · OpenCV · Flask · Caffe (pretrained age/gender models)

## Files

- `app.py` — Flask application and routes
- `face_detection/` — detection and recognition logic
- `static/` / `templates/` — web interface files
- `screenshots/` — app preview images
- `download_model.py` — fetches the pretrained age/gender Caffe models on first run
- `models/` — age_net.caffemodel, gender_net.caffemodel + their .prototxt configs (models not committed — see Setup)

## Setup

The pretrained age and gender Caffe models (`.caffemodel` files) are not committed to this repo since they're large binaries. The `.prototxt` config files are small and are committed directly.

```bash
pip install -r requirements.txt
python download_model.py
python app.py
```

`download_model.py` already has the file IDs filled in, so running it will download both models automatically — no editing needed.

### Model files (manual download, if needed)

If the script doesn't work for you, download these manually and place them in the `models/` folder before running the app:

- Age model: https://drive.google.com/file/d/18_XAs1eTtsFaeIfD-Wklh5DkFal5rYn9/view?usp=drive_link → save as `models/age_net.caffemodel`
- Gender model: https://drive.google.com/file/d/1-kyn0L0Ccb2eRY1XMsEgP-4fx_4sbZCg/view?usp=drive_link → save as `models/gender_net.caffemodel`

## License

MIT — see [LICENSE](LICENSE)
