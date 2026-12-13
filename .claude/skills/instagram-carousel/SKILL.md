---
name: instagram-carousel
description: THE way to make Fraser an Instagram carousel, start to finish. Takes a topic, an idea, Fraser's own slide copy, or an existing posts/carousel-*.md, and hands back finished 1080x1350 slide PNGs in Fraser's house style (real studio photo, white bold text in royal-blue rounded caption boxes), plus the caption, saved to the repo. Use it whenever Fraser says anything like "make me an Instagram carousel", "make a carousel about X", "do a carousel on this", "turn this into a carousel", "build/design/render the slides", "carousel this", or pastes slide copy and wants images. Always use this skill for carousels. Never use Canva, Figma, HTML/Chromium or AI image tools to make one.
---

# Instagram carousel

When Fraser asks for a carousel, run all 7 steps below without stopping to ask questions first.
Make sensible picks, deliver finished slides, and let Fraser react. One round of feedback beats five
questions up front.

**What Fraser gets back, every time:**
1. The slides as PNGs (sent as files, ready to post)
2. A contact sheet so the whole deck reads at a glance
3. The caption
4. A short note: photo used, comment keyword, anything that needs a decision

**Tools:** the renderer is `carousel-studio/make_carousel.py`. Deck format and every setting are in
`carousel-studio/README.md`. Read it once per session. Needs Pillow (`pip install pillow` if the
import fails).

---

## Step 1. Work out what you've been given

| Fraser gives you | Do this |
|---|---|
| A topic or idea ("a carousel about hooks") | Write the copy yourself (Step 2) |
| Fraser's own slide copy | Use it **word for word**. Only add line breaks for the boxes. Fix obvious typos and say which |
| "Do carousel 07" / an existing `posts/carousel-NN-*.md` | Use the slides in that file |

## Step 2. Write the copy (only when Fraser didn't)

Read `context/carousels.md` first (it's the full standard). The short version:

- **8–10 slides.** Slide 1 stops the scroll, slide 2 makes the swipe feel necessary, the middle
  delivers, the last slide is the CTA.
- **Slide 1** names the viewer and a felt pain, and says "ads". No "I" opener, no aphorism.
- **One idea per slide.** 1–4 short lines. If it reads like a paragraph, split it.
- **Fraser's register:** lowercase, casual, like a text to a mate who runs ads (see carousels 08 and
  09). No title case, no corporate words.
- **Last slide:** "comment KEYWORD and I'll send it over", tied to a real freebie.
  Check `context/business.md` for live keywords.
- Never invent numbers, results or brand claims.
- Run `python3 scripts/voice-lint.py <file>` on the copy and fix real flags.

## Step 3. Pick the photo

**House default: ONE real studio photo on every slide.** That gives the recognisable location the
profile needs.

1. Photos Fraser sends in chat → save into `carousel-studio/photos/` as `studio-<what-it-is>.jpg`
   and use them.
2. Otherwise pick from the `studio-*.jpg` files already in `carousel-studio/photos/`. Look at them
   (Read the image) and choose a tight, slightly unusual BTS frame: cameras, lights, set. Avoid one
   used on the last carousel if you can. Say which one you picked.
3. Nothing suitable → render with the grey placeholder and ask Fraser for a photo.

**Never** generate or fake a photo with AI. The whole point is that it's Fraser's real setup.

**Showing an ad as an example?** Save the ad screenshot as `photos/ad-<brand>-<format>.jpg` and use
the `ad:` setting. It sits small and rounded on the studio photo with the line of text underneath.

## Step 4. Write the deck

Create `carousel-studio/decks/<short-slug>.txt`. House style (what Fraser has approved on 07–09):

```
photo: studio-checker-lab-set.jpg
darken: 0
## your ad is probably missing a _villain_
---
photo: studio-checker-lab-set.jpg
darken: 0
# hero vs villain
the villain is the thing
your customer is fighting
the hero is whatever _beats_ it
---
photo: studio-checker-lab-set.jpg
darken: 0
ad: ad-hismile-notes-app.png
- a notes app screenshot. looks like something a mate sent you
---
photo: studio-checker-lab-set.jpg
bw: yes
want my script framework for this?
## comment HERO
- and I'll send it over
```

| Slide | Format |
|---|---|
| Cover | one `## ` line (the hook) |
| Content | optional `# ` header, then body lines. One line of copy = one box |
| Ad example | `ad:` + one `- ` line |
| CTA | `bw: yes`, the question, `## comment KEYWORD`, `- ` follow-up |

- **Text centred** (leave `y:` at the default). Fraser has asked for this every time.
- **`darken: 0`** by default. Only raise it (0.2–0.3) if text gets lost on a bright photo.
- **One underline per slide, max**, on the word that carries the meaning.

## Step 5. Render, then check it yourself

```
python3 carousel-studio/make_carousel.py carousel-studio/decks/<short-slug>.txt
```

**Read `carousel-studio/out/<short-slug>/contact-sheet.jpg` before sending anything.** Fix and
re-render if you see:
- a slide that reads as a wall of text (more than ~4 boxes): split it
- a one-word line left on its own
- text covering a face or the key part of the photo
- an underline on the wrong word, or more than one per slide
- an ad too small to read

## Step 6. Write the caption

Use the **carousel-captions** skill. Short, frames the swipe, never re-delivers the slides.

## Step 7. Save and deliver

1. **Record it** in `posts/carousel-NN-<slug>.md`, with NN = the next number after the highest
   existing one. Copy the header format from `posts/carousel-09-hero-villain.md`: status, source,
   deck, photo, keyword, the slides, the caption.
2. **Commit and push** the post file, the deck and any new photos. `out/` is gitignored, so don't
   commit PNGs.
3. **Send the files** with SendUserFile: contact sheet first, then every `slide-NN.png` in order.
4. **Reply short and scannable.** Fraser won't read a wall of text:
   - one line on what the carousel is
   - photo used
   - comment keyword. ⚠️ Flag it if it's new and needs a ManyChat trigger before posting
   - anything that needs Fraser's decision (max 2 bullets)

When Fraser sends changes, edit the deck (or the copy), re-render, resend only the slides that
changed plus the contact sheet, and update the post file.
