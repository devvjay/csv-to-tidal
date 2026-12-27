# CSV to TIDAL

<p align="left">
  <a href="https://github.com/devvjay/csv-to-tidal/stargazers">
    <img src="https://img.shields.io/github/stars/devvjay/csv-to-tidal?style=for-the-badge&logo=github&logoColor=white&label=STARS&labelColor=18181b&color=E3B341" />
  </a>
  <a href="https://github.com/devvjay/csv-to-tidal/network/members">
    <img src="https://img.shields.io/github/forks/devvjay/csv-to-tidal?style=for-the-badge&logo=git&logoColor=white&label=FORKS&labelColor=18181b&color=8957e5" />
  </a>
  <a href="https://github.com/devvjay/csv-to-tidal/watchers">
    <img src="https://img.shields.io/github/watchers/devvjay/csv-to-tidal?style=for-the-badge&logo=github&logoColor=white&label=WATCHERS&labelColor=18181b&color=2ea043" />
  </a>
</p>

A Python tool for importing Spotify playlist CSV files into TIDAL playlists.

I created this project to transfer playlists exported from Spotify using [Exportify](https://exportify.app/) into TIDAL.

## Features

- **TIDAL OAuth login** with saved session credentials
- **Smart song matching** using normalized title and artist similarity
- **Configurable confidence threshold** so you control how strict matching is
- **Featured-track handling** for titles such as `(feat. ...)` and `(with ...)`
- **Multiple CSV support** with automatic playlist file selection
- **Duplicate prevention** within each playlist import
- **Automatic retries** for temporary TIDAL/API errors
- **Import statistics** for added, skipped, and failed tracks
- **CSV reports** for unmatched, low-confidence, and failed tracks
- **Flexible CSV reading** with common encodings and column names

## Requirements

- Python 3.x
- A TIDAL account
- Spotify playlist CSV files exported with Exportify
- An internet connection

## Installation

```bash
git clone https://github.com/devvjay/csv-to-tidal.git
cd csv-to-tidal
python -m pip install tidalapi pandas
```

## Usage

1. Put your CSV files inside:

```text
csv-files-go-here/
```

2. Start the importer:

```bash
python main.py
```

3. Authenticate with TIDAL on the first run.
4. Select your CSV playlist.
5. Enter a playlist name.
6. Choose the minimum confidence threshold.
7. Confirm the import.

The importer searches TIDAL and compares each result using title and artist similarity. Tracks below the selected confidence threshold are skipped and added to the report.

## Confidence Threshold

The threshold controls how closely a TIDAL result must match the CSV track before it is added.

When prompted, enter a percentage from `0` to `100`:

```text
Minimum match confidence (0-100, press Enter for 82%):
```

- Press **Enter** to use the default: **82%**
- Enter **90** for a stricter import
- Enter **70** to allow more approximate matches
- Enter **100** to require the strongest available match

Higher thresholds reduce incorrect matches but may skip more tracks. Lower thresholds add more tracks but increase the chance of selecting the wrong song.

The threshold applies only to the current import. The default remains `82%` unless you enter another value.

## Import Reports

After an import, a report is automatically saved in:

```text
reports/
```

The report contains tracks that:

- Could not be found
- Fell below the selected confidence threshold
- Failed to add
- Encountered an unexpected error

Each report includes the source track, matched track, confidence score, status, and error information when available.

## CSV Format

Example:

```csv
Track Name,Artist Name(s)
"Die For You","The Weeknd"
"Blinding Lights","The Weeknd"
```

The importer automatically detects common track and artist column names.

## Exportify

CSV files can be exported from [Exportify](https://exportify.app/).

GitHub repository: [watsonbox/exportify](https://github.com/watsonbox/exportify)

Props to the creator of Exportify!

## Troubleshooting

If TIDAL authentication stops working, delete the saved session:

```text
tidal_token.json
```

Then run the program again.

For login issues, update the TIDAL library:

```bash
python -m pip install --upgrade tidalapi
```

## License

MIT License

## Acknowledgments

* [tidalapi](https://github.com/tamland/python-tidal)
* [pandas](https://pandas.pydata.org/)
* [Exportify](https://exportify.app/)

## Disclaimer

This project is not affiliated with or endorsed by Spotify or TIDAL.
