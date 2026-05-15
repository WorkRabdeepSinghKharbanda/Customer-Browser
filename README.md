# Customer-Browser

A lightweight custom desktop web browser built in Python using PyQt5 and the Qt WebEngine widget. It provides a clean Chromium-based browsing window with a navigation toolbar.

## Features

- Chromium-powered web rendering (via QtWebEngine)
- Navigation toolbar: Back, Forward, Reload, Home
- URL address bar with click-to-edit
- Maximized window on launch
- Default home page: Google

## Tech Stack

- **Language:** Python 3
- **UI / Engine:** PyQt5, PyQtWebEngine

## Project Structure

```
Customer-Browser/
└── cusBrowser.py   # Main browser application
```

## Setup

```bash
git clone https://github.com/WorkRabdeepSinghKharbanda/Customer-Browser.git
cd Customer-Browser
python3 -m pip install PyQt5 PyQtWebEngine
python cusBrowser.py
```

## Usage

Run `python cusBrowser.py`. A maximized browser window opens to Google. Use the toolbar to navigate.

## License

MIT
