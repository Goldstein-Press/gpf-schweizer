# GPF Goldstein Schweizer

**A Swiss grotesque for English, Hebrew, Yiddish, and transliteration.**

![GPF Goldstein Schweizer, with a lowercase a and an alef](docs/images/cover.png)

GPF Goldstein Schweizer is a strong, plain sans serif for print and screen. It has nine weights, from Thin to Black, in a normal and a condensed width. The Hebrew and the English were drawn together, with matching weights, so they can share a line or a page.

## Download

**[Download the latest version (zip)](https://github.com/Goldstein-Press/gpf-schweizer/releases/latest/download/GPF-Goldstein-Schweizer.zip)**

Unzip it, then install the files you need. Restart any design programs that were open.

| Folder | What it’s for |
| --- | --- |
| `GPF Goldstein Schweizer` | Word and most other apps: nine separate weights |
| `GPF Goldstein Schweizer condensed` | The same nine weights, condensed |
| `Variable` | InDesign and other apps with sliders for weight and width |
| `Web` | Websites (WOFF2) |

The variable fonts have “VF” at the end of their names, so you can install them alongside the others.

You can see every weight and the character set in the [specimen (PDF)](docs/GPF-Goldstein-Schweizer-specimen.pdf).

![Nine weights, normal and condensed](docs/images/weights.png)

## What’s in the fonts

**English and other European languages**

- Accents for the languages of Western and Central Europe
- Normal, tabular, raised, and lowered figures, and fractions

**Transliteration**

- ḥ and ō drawn as whole letters. They look the same whether typed as one character or as a letter plus a combining mark.
- Also ṣ, ṭ, ḳ, and ẓ, every vowel with a line above, and the half rings for alef and ayin

**Hebrew and Yiddish**

- All 27 letters, with their own spacing and kerning
- All nekudos, including rafe, kamatz katan, and ḥolam ḥaser
- All ta’amim, with meteg, paseq, sof posuk, maqaf, geresh, gershayim, and nun hafuḥa
- The Yiddish pairs and pointed letters, the shekel sign, and the Hebrew plus sign (﬩)

There are no italics, small capitals, or wide Hebrew letters yet.

![English, pointed Hebrew with ta’amim, transliteration, and Yiddish](docs/images/scripts.png)

## Weights and widths

| Name | Weight | | Name | Weight | | Name | Weight |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Thin | 100 | | Regular | 400 | | Bold | 700 |
| ExtraLight | 200 | | Medium | 500 | | ExtraBold | 800 |
| Light | 300 | | SemiBold | 600 | | Black | 900 |

In `GPFGoldsteinSchweizerVF.ttf`, weight runs from 100 to 900, and width from 75 (condensed) to 100 (normal). `GPFGoldsteinSchweizercondensedVF.ttf` is always condensed, for apps that have no width slider.

## Good to know

- **InDesign:** set Hebrew paragraphs right to left, with the Adobe World-Ready Composer.
- **Pointed text** needs more leading than plain text, especially with ta’amim.
- **Footnote marks:** † and ‡ are drawn as two and three asterisks, not as crosses. They work with automatic footnote symbols. If you set the text in another font, the usual daggers come back.
- **Outlined letters:** the variable fonts are built from overlapping shapes, which show if you give the letters an outline. The separate weights have no overlaps.
- **Short names:** some Windows apps limit font names to 31 characters. In those apps, some weights have a shorter name, such as “GPF Goldstein Schw cnd SemiBold”.
- **Nekudos and ta’amim** were checked by computer in a sample of 16,000 of the word forms in Tanaḥ. In the normal width, marks touch each other or a letter in fewer than 1 in 1,000 words of running text. In the condensed width it is up to 1 in 500, in Black.
- **Tested in** Google Chrome and InDesign 22.1. It hasn’t been tested in Word yet.

## Using it on a website

```css
@font-face {
  font-family: "GPF Goldstein Schweizer";
  src: url("GPFGoldsteinSchweizerVF.woff2") format("woff2");
  font-weight: 100 900;
  font-stretch: 75% 100%;
  font-display: swap;
}

h1 {
  font-family: "GPF Goldstein Schweizer", sans-serif;
  font-weight: 800;
  font-stretch: 75%; /* condensed */
}
```

## The design

Helvetica was the model for the proportions of the English and its closed shapes. Every outline was drawn new for this typeface, and none was copied or traced from another font. Some details are deliberately different: round dots, a straight leg on the R, no spur on the G, and no tail on the a.

The Hebrew was redrawn in version 1.200 to match the English more closely: full curves in the round letters, and horizontal strokes as heavy as the uprights.

Helvetica is a trademark of Monotype. GPF Goldstein Schweizer is not connected with Monotype.

## Licence

Copyright 2026 Tomáš Kříha Goldstein, Goldstein Press (goldsteinpress.com)

GPF Goldstein Schweizer is free to use under the [SIL Open Font License 1.1](OFL.txt).

- **You can** use it in personal and commercial work, including printed books, PDFs, logos, and websites, and you can change it and share it.
- **You can’t** sell the fonts by themselves.
- **If you share it**, changed or unchanged, keep this licence and the copyright notice with it.

This is a summary only. The [full licence](OFL.txt) is what applies.

## Feedback

Please report problems by [opening an issue](https://github.com/Goldstein-Press/gpf-schweizer/issues), or write to [editor@goldsteinpress.com](mailto:editor@goldsteinpress.com).

GPF Goldstein Schweizer is a Goldstein Press Foundry typeface, published by [Goldstein Press](https://goldsteinpress.com).
