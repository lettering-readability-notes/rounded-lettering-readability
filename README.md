# Rounded Lettering Readability

Notes on keeping rounded and bubble lettering readable at small sizes, from the maker of BubbleFonts. This repository collects the checks behind a simple claim: playful lettering only works when it can be read on the first pass, at feed size, on someone else's phone.

## Why bubble lettering fails at caption size

Inflated letterforms borrow their charm from hand-painted signage, 1970s display type, graffiti, and children's publishing. The same inflation creates three failure modes. First, closed counters fill in: the white space inside a, e, o, and s shrinks until those letters approach solid blobs. Second, look-alike letters merge, because rounding removes the corners and terminals that distinguish shapes. Third, words get wider, so long styled words wrap, truncate, or collide with interface elements such as badges and timestamps.

## Check 1: preview at real display size

Judge a style at the size audiences see, not the size it was designed. Shrink the line to feed width, then to comment-thread width, and read it without zooming. If a word needs a second look, change the spacing before changing the size: a little extra letter-spacing separates shapes efficiently, while enlargement lengthens the line and invites truncation. Material Design treats line height and letter-spacing as legibility decisions rather than decoration ([Material Design typography](https://m3.material.io/styles/typography/overview)).

## Check 2: test confusable pairs in the actual word

Test o against a, i against l and 1, rn against m, cl against d, and vv against w, inside the real name or caption rather than in an alphabet specimen. Reading the line upside down defeats word recognition and exposes ambiguous shapes. If meaning depends on one risky pair, choose a different style instead of hoping readers will infer the intended letter.

## Check 3: measure contrast, do not guess it

Pale outlines on busy photographs vanish outdoors. The Web Content Accessibility Guidelines require a contrast ratio of at least 4.5:1 for normal text and 3:1 for large text ([WCAG 2.2](https://www.w3.org/TR/WCAG22/#contrast-minimum)). Rounded letters need that margin more than ordinary ones because their soft edges are the first boundary low contrast erases. A plain background, a solid panel, or dark text on a light field outperforms gradients and double outlines. Verify in grayscale and bright light.

## Check 4: front-load the message

People scan online text rather than reading every word; Nielsen Norman Group's reading research shows attention concentrating on early words and headings ([Nielsen Norman Group](https://www.nngroup.com/articles/how-users-read-on-the-web/)). Put the important word first, decorate only a few words in a row, keep one idea per line, and let plain text carry explanation. GOV.UK content guidance makes the same point for public services: short sentences and front-loaded meaning ([GOV.UK](https://www.gov.uk/guidance/content-design/writing-for-gov-uk)).

## Check 5: test where the text will live

Most decorative styles are Unicode characters, not fonts. Unicode assigns code points to abstract characters while devices supply the shapes, so rendering varies across platforms ([Unicode Standard](https://www.unicode.org/versions/latest/)). Search may not match a styled spelling to the plain one, and normalization support varies ([UAX #15](https://www.unicode.org/reports/tr15/)). Screen readers may announce styled characters descriptively or skip them, so identity should never depend on styling alone. Paste the final line into a search field, a plain text editor, a comment thread, and a second device before publishing.

## Styles

I put together 144 free rounded styles with readability notes. To compare them at real sizes and apply the checks above, [find out more](https://bubblefonts.com/).
