# Editing the English edition

This page explains how to translate and edit the English edition of the [#25楽園 Archive](https://25rakuen.github.io/en/). The Japanese editing guide is on the [Home](Home) page.

The English edition uses the same layout as the Japanese site. Its text lives in files with the same names as the Japanese ones:

- Tables and lists: the `_data/en/` folder (for example, `_data/en/world.yml`)
- Prose: the `_includes/text/en/` folder (for example, `_includes/text/en/story.md`)

Every English file already exists, so you never need to create a new one. Sections that have not been translated yet are hidden from the English page and listed under "More in Japanese" at the bottom, with links to the Japanese site. If only part of a section is untranslated, a one-line link to the Japanese site appears in its place.

---

## How to edit on GitHub

1. Open the file you want to translate.
2. Click the pencil icon (Edit this file) at the top right.
3. Make your changes.
4. Click "Commit changes...", write a short note about what you changed, and save.
5. The site updates in 1–2 minutes. You can follow the progress in the "Actions" tab: a green check means done, a red × means an error.
6. If the page still looks old, force-reload your browser (Windows: `Ctrl + Shift + R` / Mac: `Cmd + Shift + R`).

If you are not a member of the editors' group, saving creates a "Propose changes" pull request instead. An editor will review it and merge it.

---

## Translating a `.yml` file

1. Open the file in `_data/en/`. The first line says `translated: false`, followed by a copy of the Japanese content.
2. Replace the Japanese text with English. Keep values such as `id`, `color`, `kind`, `year`, `url`, and `type` exactly as they are in the Japanese file.
3. Change the first line to `translated: true` and save. The section then appears on the English page.

While the file says `translated: false`, nothing from it shows on the English page, so you can translate a little at a time and switch it on when you are done.

Rules for `.yml` files:

- Put text inside `" "`. This keeps characters such as `#` and `:` from breaking the file.
- Keep the indentation (the spaces at the start of each line) aligned with the surrounding lines. Use spaces, not tabs.
- List items start with `- ` (a hyphen and a space).

## Translating a `.md` file

1. Open the file in `_includes/text/en/`. The first line is `<!-- untranslated -->`, followed by the Japanese text for reference.
2. Replace the Japanese text with English.
3. Delete the `<!-- untranslated -->` line and save. The text then appears on the English page.

In `.md` files, leave a blank line between paragraphs, and write bold text as `**bold**`. A line that starts with `#` becomes a heading, so do not start a sentence with "#25楽園"; write “#25楽園” in quotation marks instead.

## When the Japanese text changes

Changes to the Japanese site do not update the English edition automatically. If you change a section that has already been translated, please update the English text too, or open an Issue so that someone else can.

---

## Style guide

The rules below are provisional. They describe how the English edition is written for now, and they may change as we discuss them. Suggestions are welcome in an Issue or a pull request.

- Coined terms are written as "romanized Japanese (provisional English translation)." We will follow the author's preference if they give one.
- Character names are written in Japanese order, family name first, with the family name in capitals (for example, WATANABE Shangri-La Nagi, YAMADA Zero). This follows a common convention for Japanese names in English and makes the order clear. After the first mention, the given name alone is fine (Nagi, Zero). This is a provisional choice for now, and it may change after discussion or if the author has a preference.
- Hashtags such as `#25楽園` and the per-character Origin hashtags stay in Japanese, because they are what people search for.
- Quotes from the author are marked as translations (for example, "post on November 6, 2026; translated").

| Japanese | English edition |
|---|---|
| 不立川特区 | Futachikawa Tokku (Futachikawa Special Zone for Population Growth) |
| 楽園実験 | Rakuen Jikken (The Paradise Experiment) |
| 編纂/編纂者 | Hensan / Hensansha (compilation / compilers) |
| 狩人 | Kariudo (Hunter) |
| 逆輸入 | Gyaku-yunyū (reverse import) |
| 第一〜第三号国民 | Class 1–3 Citizens |
| 人類存続庁 | Jinrui Sonzoku-chō (Agency for Human Survival) |
| 聖ユニバース学院 | St. Universe Academy |

The other in-world and meta terms are listed, with their provisional translations, in the [Glossary of the English edition](https://25rakuen.github.io/en/#glossary) (`_data/en/glossary.yml`).

The translations in this table are provisional. They were drafted by the site's maintainer, who is not a native English speaker. If you have a better idea for any of them, or would like to help settle on consistent terms, please suggest it in an Issue or a pull request. Contributions are very welcome.

### Word choice and GitHub's policies

The English edition is likely to be read more widely, including by people outside the fandom, so please choose words that cannot be misread as sexual or as glorifying violence.

- Many characters are high school students (Nagi and Zero are 16). Do not add any romantic or physical nuance that is not in the Japanese, and never anything sexual.
- Watch for phrases that are innocent in Japanese but suggestive in English. For example, 一緒に眠る should never become "sleep together." Describe couples only by their relationship (childhood friends, girlfriends, and so on), without any physical details.
- For population-policy terms, use neutral words such as "reproduction" or "childbearing," not "breeding" or "mating" (for example, 世代交代交配の義務化 = Mandatory reproduction for generational turnover).
- Translate violent terms plainly and briefly (for example, "sent to kill," "assassin"). Do not make them more vivid than the Japanese.
- If you are unsure about a word, keep the Japanese section untranslated and ask in an Issue.

---

## Content rules

These rules come from our agreement with the author. Please always follow them:

- Include only information that is public and free to view on X, pixiv, BOOTH, and similar sites.
- Do not include Discord-only information or paid content. If a paid story is released, include only its title and a brief summary.
- Do not include settings that have not been revealed yet, unless the author has said it is fine.
- Base the content on information suitable for readers without an age restriction (around 15+). The site is hosted on GitHub Pages, so it must also follow [GitHub's Acceptable Use Policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies).
- Do not write any sexual content, even if it is marked as hidden. Never write anything sexually suggestive about minor characters.
- Mention violence, death, and other R-18G elements only briefly ("what kind of elements there are"). Do not describe them in detail or emphasize them. Mark such information so that it is hidden by default (see "R-18G related information" below).
- When in doubt, do not write it; link to the author's post instead. Do not post the text or images of age-restricted works (such as R-18G) themselves.
- When you write a guess, make it clear that it is a guess.

Images:

- Only illustrations of this work drawn by the author (野良犬アンタッチャブル, also as サントウカ) and short excerpts of the manga (no more than 1–2 pages) may be used.
- Do not use images that involve other illustrators (such as the commissioned title logo).
- Even for the author's own art, do not use images with sexual elements (such as open clothing or underwear) or prominent blood, bodies, or weapons. If needed, crop to a safe part or just link to the original post.
- Do not post the whole manga. Link to the original posts instead.
- Always link each image to its original post.

### R-18G related information (violence, death)

The site has a "Show R-18G (violence, death) information" button near the top. Anything marked as below stays hidden until a reader presses it. This mark is for brief mentions of R-18G elements such as violence and death. It is not a way to post sexual content. The marks work the same way in the Japanese and English files.

- In a `.yml` file, add `sensitive: true` to the item (sources, timeline events, relationship rows, glossary terms, schedule items, setting cards).
- For a character, write the item under `points_sensitive:` instead of `points:`.
- In a `.md` file, wrap the part in `<div class="sens" markdown="1">` and `</div>`, with a blank line after the opening tag and before the closing tag.

Marked items show a small "R-18G" badge, and the number of hidden items appears next to the button.

When you open a pull request, its description includes a checklist of these rules. The automatic check stays red until every item is checked.
