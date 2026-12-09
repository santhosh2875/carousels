# Instagram carousels (comment LINK → freebie in DMs)

Three carousels, 1080 x 1350 (4:5). Every one asks people to comment **LINK**.

| Folder | Carousel | Slides | Freebie sent in the DM |
|---|---|---|---|
| prompt/ | "This villa doesn't exist" | 8 | The Villa Prompt Pack (22-page PDF, all 42 prompts) |
| tools/  | "7 AI tools that feel illegal to know" | 9 | The AI Website Stack (4 pages) |
| luxury/ | "Websites that sell ₹10 crore villas have these 5 things" | 9 | The Luxury Website Checklist (5 pages) |

In each folder: `out/01.png…` (upload in order), `freebie.pdf`, `caption.txt` (caption, pinned comment, auto-DM, follow-up).

Rebuild:
- slides: `python -I -X utf8 tools/carousel/render.py slides carousels/<name>/slides.html carousels/<name>/out`
- freebies: `python -I -X utf8 tools/carousel/make_freebies.py`, then `python -I -X utf8 tools/carousel/render.py pdf carousels/<name>/freebie.html carousels/<name>/freebie.pdf`
- the Sunline demo link in the luxury checklist: set `SUNLINE_URL` before make_freebies.py.

Before posting:
1. Put each PDF online and paste its link into the auto-DM ([PDF LINK]).
2. The same word LINK is used on all three posts, so the auto-DM rule must be per post (in ManyChat: a "Post or Reel comments" trigger on that one post, keyword LINK), or every post would send the same PDF.
3. The luxury post promises a live demo: Sunline has to be online first ([DEMO LINK]).
4. Post one carousel at a time, a few days apart, and reply to the first comments quickly.

Pictures: Sunline (our own Higgsfield pictures and screenshots of our own demo sites), Lumen stadium. No client material.
