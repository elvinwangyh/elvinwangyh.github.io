# elvinwangyh.github.io

Personal CV page for Wang Yuhui (Elvin), served by GitHub Pages at https://elvinwangyh.github.io/

## Files

| File | Purpose |
|---|---|
| `index.html` | The page (single file, no build step) |
| `cv.pdf` | Downloadable CV, linked from the page |
| `fonts/` | IBM Plex Sans in three weights, with its licence. The page loads its fonts from here |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

## Look

The page follows Macro Review's look (IBM Carbon, White theme). The colours, type sizes and spacing are at the top of the `<style>` block in `index.html`. If Macro Review's look changes, change them here too.

## Updating

- **CV:** check the new file against the last line of this page, then replace `cv.pdf` (keep the same name) and commit.
- **Contact form:** it posts to Web3Forms, which emails each message on. The form's `access_key` in `index.html` is public by design. The page says Web3Forms keeps a copy for 30 days, so keep the setting there the same.
- **Page text:** edit `index.html` and update the "Last updated" line in the footer.
- Changes go live within a minute or two of each commit.

Do not commit phone numbers, position sizes or other private details: the repository and its history are public.
