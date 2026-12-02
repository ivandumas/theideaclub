The Idea Club turns one person's idea into a real thing: a gift with a name on it, a party kit, a whole celebration. Everything in this identity comes out of the logo: puffy blue letters, a cream ground and one yellow spark.

## What the brand stands on

- **The spark is the idea.** The four-point star in the logo marks the moment an idea lands. Use one hero spark per piece, in `accent`.
- **Soft and round.** The logo has no straight corners, so neither does the brand. Reach for `radius-pill` first.
- **Handmade, finished properly.** Stickers and collage sit on top of a tidy, left-aligned layout. The playful layer is never the structure.
- **The client's idea is the hero.** The brand palette stays small so that each party's own colours can be loud inside the photos and the product. Frames, labels and type stay on brand.

## Voice

- Warm, quick and capable. Short sentences. Say "you" and "we".
- Sentence case everywhere. Uppercase belongs only to the `label` style.
- The tagline is "From idea to reality." In Spanish: "De la idea a la realidad."
- Write in the reader's language, Spanish or English, and never mix the two inside one sentence. The name stays "The Idea Club" in both.
- Lines in the brand voice: "Tell us the idea." · "You bring the idea. We make it real." · "Made for Sofía." · "Cuéntanos la idea." · "Tú traes la idea. Nosotros la hacemos realidad."
- Every job is an idea with a number: "Idea Nº 014". Use it on tickets, tags and captions.
- No emoji inside designed pieces. The spark does that job.

## Logo

- Use the files in **Logos**; never retype the name in a font to stand in for the logo.
- Primary: `the-idea-club-logo-blue` on `cream`. Reversed: `the-idea-club-logo-cream` on `club-blue` or `ink`.
- On `spark`, `bubblegum` and `periwinkle` use `the-idea-club-logo-mono-blue`. On `tomato` use `the-idea-club-logo-mono-cream`. One-colour print (stamps, foil, embossing) takes a mono file.
- Clear space: the height of the spark on every side.
- Minimum width: 120px on screen, 30mm in print. Below that the ™ closes up.
- The logo sits on a flat colour. Over a photo or a pattern, put it on a sticker or a block first.
- Never tilt, outline, stretch, recolour or add a shadow to the logo. The stacked tilt is already drawn in.
- The logo is the only puffy lettering in the brand. Never set other words in a bubble typeface.

## Colour

Seven colours, three of them from the logo.

| Token | Hex | Role |
| --- | --- | --- |
| `club-blue` | #1B26CE | The brand colour: logo, headlines, primary fills |
| `cream` | #FDF6E3 | The ground |
| `spark` | #FEC446 | The accent: the star, one highlight |
| `ink` | #10143F | Body copy on cream; text on the tints |
| `tomato` | #D2351B | The loud one: dates, "new", one sticker |
| `bubblegum` | #F8B9D2 | Soft tint for stickers and photo grounds |
| `periwinkle` | #C5CCFF | Quiet tint of the blue for blocks, tags, gingham |

- Aim for roughly 60% `cream`, 25% `club-blue`, 10% tints and 5% `spark` or `tomato` across a feed or a printed set.
- One loud accent per piece: `spark` or `tomato`, not both at full size.
- Build layouts with the theme tokens (`surface`, `text`, `brand`, `on-brand`, `accent`) so a piece can flip between the Cream theme and the Club Blue theme without redrawing.
- Text and ground come from the **Pairings** card. Never put `ink` or `tomato` on `club-blue`, and never set text in `spark` on `cream`.
- Colour never carries meaning alone: a "new" sticker says "new".

## Type

- **Fraunces Soft** (`display`) for headlines. It is Fraunces with the Soft axis at 100 and Wonk off; in a tool without the font file, pick Fraunces and set those two axes.
- **Figtree** (`sans`) for everything people read at length.
- **DM Mono** (`mono`) for labels, ticket numbers and fill-in lines.
- Set headlines in `display-xl` to `display-sm`, in `brand`, sentence case, left-aligned. Two to five words is best.
- Put one or two words of a headline in italic (`display-italic`): the word that is the idea. "Tell us the *idea.*"
- Set body copy in `body`, in `text`. Use `lead` for the one sentence under a headline.
- Set `label` in uppercase, one line at most.
- Never set a paragraph in Fraunces Soft, and never add a fourth typeface.
- All three families are open source under the SIL Open Font License; the licence texts sit beside the font files.

## Shape, sticker and pattern

- Corners: `radius-pill` for buttons, tags and stickers; `radius-md` for photos and cards; `radius-lg` for panels and big blocks.
- A sticker is a shape with a cream die-cut border (`stroke-sticker`), the one shadow (`shadow-sticker`) and a tilt (`tilt-left`, `tilt-right`, `tilt-big`). At most three per piece; no two at the same angle.
- Text blocks and the logo are never tilted. Only stickers and cut-out photos tilt.
- Small sparks may end a line or sit inside a tag. Outside the spark field, never show more than three sparks together.
- Two patterns: the spark field on `club-blue` and gingham in `periwinkle`. One per piece, never under running text.
- `shadow-sticker` is the only shadow. No gradients, glows or outlined type.
- Every finished job travels with an **Idea ticket**.

## Imagery

- Photograph from directly above or straight on, in daylight, on one flat colour: `cream`, `bubblegum`, `periwinkle`, or the party's own colour.
- Hands are welcome: tying, placing, holding. Faces are optional.
- For collage, cut the photo out, give it a cream border and tilt it. Overlap stickers onto photos by about a third.
- The signature format is **the idea beside the reality**: the sketch, reference or message on the left, the finished thing on the right.

## Layout

- Left-align. Headline top-left, logo small in a corner, label and page count along the bottom edge.
- Padding is `space-6` on cards and tickets; on a 1080 × 1350 post the margin is 96px.
- Alternate `cream` and `club-blue` grounds across a carousel or a feed row; give a tint ground to collage posts.
- Leave the ground visible. If a piece feels empty, enlarge the headline before adding another sticker.

## Motion

- Stickers pop in with a small overshoot and settle at their tilt. The spark scales up once, in about 300ms.
- Nothing loops, and nothing moves while someone is reading.

## Accessibility

- Text holds 4.5:1 on its ground in both themes; the ratios are in each colour token's note.
- The focus ring is 2px solid `focus`, offset 3px so it sits on the surface.
