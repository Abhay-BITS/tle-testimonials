# Our Testimonials (TLE Eliminators website section)

A testimonials section built from real LinkedIn posts by TLE students. Two rows of cards drift across the page, in the same style as the current "This is what our past students say" section.

Live preview: https://tle-testimonials.vercel.app ([dark mode](https://tle-testimonials.vercel.app/?theme=dark), [dark mode with bright cards](https://tle-testimonials.vercel.app/?theme=dark&cards=light))

![Section in light mode](preview-desktop.png)

## Run it

It is plain HTML, CSS and JavaScript with no build step. Open `index.html` in a browser.

## Files

| File | What it is |
|---|---|
| `index.html` | The section, its CSS and its script, inside a stand-in TLE navbar and footer |
| `posts.js` | The 38 cards, in display order |
| `assets/avatars`, `assets/media` | Student photos and post images, stored here because LinkedIn's image links expire |
| `preview-*.png`, `compare-dark-modes.png` | Screenshots for reference, not used by the page |

## Add it to tle-eliminators.com

Copy these from `index.html`:

1. The markup between the two "Our Testimonials section" comments.
2. Every `.lw-*` CSS rule, and the colour variables at the top of the stylesheet (`:root`, `html[data-theme="dark"]` and the two "Bright cards" blocks). The cards have no colours without them. Names like `--ink` and `--line` are generic, so rename or scope them if the site already uses them.
3. `posts.js`, `assets/`, and the last script in the file.

Leave out the navbar, the footer and the small script in `<head>`. They only exist for the preview.

The site needs the Inter font and `box-sizing: border-box`, both of which the preview sets itself.

## Add or change a card

Cards are objects in `posts.js`. Rows are filled alternately: first card to row 1, second to row 2, and so on.

| Field | Notes |
|---|---|
| `name`, `course`, `url` | `url` is the LinkedIn post, opened by the icon on the card |
| `text` | The student's own words, from the first line of the post. End on a full sentence. A card fits about 12 lines, or 6 with an image. Longer text is cut off |
| `avatar` | Optional. Without it the card shows the first letter of the name |
| `image` | Optional |
| `imageFit`, `imagePos` | How the image is cropped, for example `cover` and `50% 15%` |
| `imageBg` | Panel colour behind an image that uses `contain` |
| `imageTone` | `light` images are dimmed slightly in dark mode, `dark` ones are not |

## Behaviour

- Rows pause on hover. Visitors can also drag, swipe, scroll sideways or use the arrows.
- Dark mode follows the site's own switch (`data-theme="dark"` on `<html>`).
- In dark mode, a "Bright cards" switch turns the cards white. The choice is saved in `localStorage` as `lw-cards`.
- For visitors who have reduced motion turned on, the rows do not drift by themselves.

Drift speed and number of rows are the `SPEED` and `ROWS` constants at the top of the script.
