# FML back catalogue

Open `index.html` in a browser, or publish it through GitHub Pages. It is a self-contained page: no libraries, external fonts, server or Spotify credentials are needed. Only `index.html` is needed for hosting.

## Updating the archive

Keep the original `season1.zip` and `season2.zip` exports beside the page. Edit `scripts/page.html` for design or search changes, then run:

```sh
python scripts/build.py
```

The builder uses Python's standard library. To include future seasons, extend the season list in `scripts/build.py` and update the page's season options and summary text.

## How results are calculated

- All 646 exported submissions are included: 302 from S1 and 344 from S2. Repeat picks remain separate entries.
- Rounds are numbered by their earliest submission timestamp within each season. Round creation order agrees with this in both exports. Earworms is S1R6.
- Scores sum `Points Assigned`, including negative points, using season, round ID and Spotify URI. These are net points, not a count of voters.
- Placings are calculated from those scores within the complete round, before filtering. Equal scores share a competition rank (1, 1, 3). Medals represent places 1–3. Any Music League tie-break or penalty not represented in the CSV cannot be reconstructed.
- `Visible To Voters` is not used to exclude songs: entries marked No still have votes in these exports.
- The published page includes submitter names, and named vote breakdowns (hover, focus or tap a score). Zero-point votes are omitted. Submission and voting comments are not included.
- Track links use exported Spotify IDs. Artist IDs are absent, so artist links open Spotify searches. The export's comma-and-space artist separator is used for separate links; names containing that same separator are inherently ambiguous in this CSV format.

## Search

Search across title, artists, submitter and round. Words can appear in any order and across different fields. Accents and punctuation are normalised. Round codes match exactly, so S1R1 excludes S1R10–19; spaced codes such as S1 R1 work too. This is forgiving text matching, not typo correction or an automatic duplicate verdict: different recordings, covers and remasters may need a separate artist/title search.

Filters and search are saved in the URL. Copy view link is useful once hosted; a local-file link is only useful on the same computer. Round names link to their playlists, and selecting a round also reveals its original prompt.

The fixed table column definitions prevent resizing during filtering. At widths up to 600 pixels, submissions become compact cards with the same round colours and score controls; wider tablets retain a horizontally scrollable table.

## Checks

```sh
python -m unittest discover -s scripts -p "test_*.py"
node scripts/test-page.cjs
```
