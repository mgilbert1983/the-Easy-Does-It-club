# The Easy Does It club

Official store site for remastered gatefold vinyl (with lyric & photo books), first-ever cassettes, CDs, and print-on-demand merch (t-shirts, stickers, posters).

Built from the Paws n' Play site's layout: same splash screen, sticky header and menu, ticker, parallax banners, scroll reveal, legal bar and contact form. The dog-café features (booking, waivers, accounts, admin, database) were removed.

This is a separate repository. Nothing here is connected to the Paws n' Play site or its domain.

## How selling works

The site is a shop window. It does not take payments itself. Every buy button links out:

- **Vinyl and CD** → elasticStage store page (made on demand, single copies, deluxe gatefold with booklets).
- **Cassettes, downloads and merch** → Bandcamp. After Bandcamp pays you, place the order with Gelato (merch) or your cassette supplier, shipped to the fan.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site: styles, content and scripts |
| `mobile_css.css` | Small phone-only safeguards |
| `images/` | Grey placeholder images, each labelled with its file name and size |
| `IMAGE-LIST.txt` | Every image, its size and where it appears |

## Things to fill in

1. **Images:** replace each file in `images/` with your art, keeping the same file name. See `IMAGE-LIST.txt`.
2. **Store links:** near the bottom of `index.html`, find `STORE LINKS`.
   - `BANDCAMP`: your Bandcamp home page.
   - `CHECKOUT`: one link per item (Bandcamp page or elasticStage store page). Empty items show "not on sale yet".
3. **Text:** album titles, prices, tracklist, story, FAQ shipping times.
4. **Social links:** in the legal bar near the bottom of the page, replace each `#`.
5. **Bandcamp player:** paste the album's embed `<iframe>` into the box in the Listen section.
6. **Contact form:** messages go to the address in the form's `action` (FormSubmit). The first message sends an activation email; click it once.

## Changing the look

- Colours and fonts: the `TOKENS` block at the top of the `<style>` in `index.html`.
- Parallax strength: in the script, `* -0.1` inside `paint()`. Parallax runs on screens wider than 768px and is off for visitors who prefer reduced motion.
- Hero image drift: `HERO_FROM` / `HERO_TO` in the script.

## Going live (GitHub Pages)

Settings → Pages → Deploy from a branch → `main` / root. To use your own domain, add it in Settings → Pages (this creates a `CNAME` file). Do not reuse `pawsnplay.ca`.
