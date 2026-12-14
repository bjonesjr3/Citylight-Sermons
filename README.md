# Citylight-Sermons

Asset storage for Citylight Church sermons: PDFs, images, and other files that sermon pages link to. Kept separate from the website platform so the files stay available if we ever leave Squarespace.

## Evergreen Folder Structure

Files are organized by year and Sunday ISO date so the repository stays clean and chronological across years:

```text
<YYYY>/
  <YYYY-MM-DD>/
    <YYYY-MM-DD>_<Title>_Image.<ext>                              # Single shared title graphic (both locations)
    Sermon-Notes-Discussion-Questions-<D>-<Month>-<YYYY>.pdf      # Single combined multi-site Discussion Guide PDF
    <YYYY-MM-DD>_<Title>_<Speaker>_Transcript.pdf                 # Per-location cleaned transcript PDF
    <YYYY-MM-DD>_<Title>_<Speaker>_Manuscript.pdf                 # Optional preaching manuscript PDF (never .docx)
```

If both locations share the same preacher and title in a given week, `<Location>` (`FallsChurch` or `Reston`) is appended after `<Speaker>` to prevent collisions.

## Public Base URL

All files are served directly via GitHub Pages:

`https://wearecitylight.github.io/Citylight-Sermons/<YYYY>/<YYYY-MM-DD>/<filename>`
