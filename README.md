# CSV to TIDAL

<p align="center">
  <a href="https://github.com/devvjay/csv-to-tidal/stargazers">
    <img src="https://img.shields.io/github/stars/devvjay/csv-to-tidal?style=for-the-badge&logo=github&logoColor=white&label=STARS&labelColor=18181b&color=E3B341" alt="Stars">
  </a>
  <a href="https://github.com/devvjay/csv-to-tidal/network/members">
    <img src="https://img.shields.io/github/forks/devvjay/csv-to-tidal?style=for-the-badge&logo=git&logoColor=white&label=FORKS&labelColor=18181b&color=8957e5" alt="Forks">
  </a>
  <a href="https://github.com/devvjay/csv-to-tidal/watchers">
    <img src="https://img.shields.io/github/watchers/devvjay/csv-to-tidal?style=for-the-badge&logo=github&logoColor=white&label=WATCHERS&labelColor=18181b&color=2ea043" alt="Watchers">
  </a>
</p>

A Python tool for importing Spotify playlist CSV files into TIDAL playlists. It is designed for playlists exported with [Exportify](https://exportify.app/).

## Features

- TIDAL OAuth login with saved session credentials
- Smart title and artist matching, including featured-track titles
- Configurable match-confidence threshold
- Multiple CSV selection and duplicate prevention
- Automatic retries for temporary API errors
- Import statistics and CSV reports
- Support for common CSV encodings and column names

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

3. Authenticate with TIDAL.
4. Select a CSV playlist and enter a playlist name.
5. Choose whether to use a confidence threshold.
6. Confirm the import.

## Confidence Threshold

The threshold controls how closely a TIDAL result must match the CSV track:

- **Higher values** are stricter and skip more songs.
- **Lower values** accept more approximate matches.
- **No threshold** accepts found TIDAL matches without a confidence cutoff.

When prompted, press **Enter** or enter **Y** to use a threshold, or enter **N** to disable it.

If you use a threshold, enter a percentage from `1` to `100`:

```text
Minimum match confidence (1-100, press Enter for 82%):
```

- Press **Enter** for the default **82%**
- Enter **90** for stricter matching
- Enter **70** for looser matching
- Enter **100** for the strongest available match

The threshold applies only to the current import. Choosing **N** does not add songs when TIDAL returns no result; it only removes the confidence cutoff for found matches.

## Import Reports

After an import, a report is automatically saved in:

```text
reports/
```

Reports include tracks that could not be found, fell below the threshold, failed to add, or encountered an error. Each row includes the source track, matched track, confidence score, status, and error when available.

## CSV Format

Example:

```csv
Track Name,Artist Name(s)
"Die For You","The Weeknd"
"Blinding Lights","The Weeknd"
```

The importer detects common track and artist column names automatically.

## Exportify

Export CSV files from [Exportify](https://exportify.app/) ([GitHub](https://github.com/watsonbox/exportify)).

## Troubleshooting

If authentication stops working, delete the saved session:

```text
tidal_token.json
```

Then run the program again. For login issues, update the TIDAL library:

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
