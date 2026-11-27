# Amazon KDP Quality Checklist

**A free, open-source Claude skill that checks your Kindle eBook or KDP paperback before you upload it, so it passes Amazon's review the first time.**

Every rule here is summarized from Amazon KDP's own help pages and Terms and Conditions, with the topic IDs listed so you can check them yourself. It also includes a mandatory pre-submission gate and account-risk rules for avoiding "disappointing customer experience" rejections.

---

## What it helps you avoid

- A coloring, puzzle or journal book **blocked** because it was uploaded as a Kindle eBook
- An EPUB that looks **cropped, tiny or split** on phones (fixed-layout / landscape slides)
- **Critical formatting issues** that pull a book from sale: forced colors, inline page numbers, cut-off tables
- Print files rejected for **margins, bleed, spine width or cover size**
- Titles that **lock** 72 hours after publishing with a typo in them
- **Author names** in the KDP form that don't match the cover and title page
- Children's books with a **reading age** outside KDP's ranges (0-2, 3-5, 6-8, 9-12)
- **Padded or repetitive** coloring and activity books, and **upscaled low-resolution** art
- Missing or wrong **AI-generated content** disclosure
- Covers or ads that break Amazon's **trademark and badge** rules

## What's inside

| Section | Covers |
|---|---|
| 1. Kindle or paperback? | Which book types KDP says are unsuited to Kindle |
| 2. File format | Reflowable EPUB, TOC, headings, cover handling, fonts, dark mode |
| 3. Formatting rules | KDP's Critical / Distracting issues |
| 3b. Manuscript structure | Headings, paragraphs, front and back matter |
| 4. Content quality | "Disappointing content", duplicates, bonus content, companion books |
| 5. Metadata, cover, links | Title rules, cover size, allowed links |
| 6. Disclosures | AI-generated vs AI-assisted, copyright, offensive content |
| 7. Paperback print specs | Trim, margins by page count, bleed, spine formula, cover size, PDF clean-up |
| 8. Listing and pricing | Form fields, royalties, ISBN, weekly submission limits |
| Setup and timelines | ISBN and imprint rules, review times, what locks after publishing |
| Trademarks and badges | "Available at Amazon" badge rules |
| KDP Help Center rules | Metadata, reading ages, low-content vs activity books, bonus content, paperback covers, Cover Studio, groundwood paper, print review fixes, IP rights |
| Terms and Conditions | One account, rights warranties, royalties at risk, confidentiality, KDP Select |
| Account-risk rules | What to do after a rejection |
| Pre-submission gate | 9 yes/no checks before calling a book ready |

## Install

### Claude Code

```bash
git clone https://github.com/arslanahmedbhutto/amazon-kdp-quality-checklist.git
mkdir -p ~/.claude/skills
cp -r amazon-kdp-quality-checklist/kdp-ebook-quality-checklist ~/.claude/skills/
```

### Claude apps (claude.ai / desktop)

1. Download this repo as a ZIP (green **Code** button > **Download ZIP**).
2. Zip just the `kdp-ebook-quality-checklist` folder.
3. Upload it as a skill in Claude's settings (Capabilities > Skills).

## How to use it

Ask Claude things like:

- "Use `/kdp-ebook-quality-checklist` to check my EPUB before I upload it."
- "Is a coloring book allowed as a Kindle eBook?"
- "Work out the cover size and spine width for a 120-page 6x9 paperback on cream paper."
- "Review my KDP title, subtitle, keywords and description for problems."

The skill reads as plain Markdown too, so you can use [`SKILL.md`](kdp-ebook-quality-checklist/SKILL.md) as a manual checklist without Claude.

## Sources

KDP help topics summarized (check the live page at `kdp.amazon.com/en_US/help/topic/<ID>`):

| Topic | ID |
|---|---|
| Guide to Kindle Content Quality | G200952510 |
| Content Guidelines | G200672390 |
| eBook Manuscript Formatting Guide | G200645680 |
| Paperback Submission Guidelines | G201857950 |
| Book setup | G202172740 |
| Timelines | G202173620 |
| ISBN and Imprint | G201834170 |
| Trademark Usage Guidelines | G9WES4WJAC3GUVSV |
| Metadata Guidelines for Books | G201097560 |
| Intellectual Property Rights FAQ | G200672400 |
| Bonus Content | G202018960 |
| KDP Categories | G200652170 |
| Low-Content Books | GGE5T76TWKA85DJM |
| Create a Paperback Cover | G201953020 |
| Groundwood Paper | G99WKT9FARBGHBJF |
| Cover Studio | GZCSY2RL5G699Y4D |
| Fix Paperback and Hardcover Formatting Issues | G201834260 |
| KDP Terms and Conditions | kdp.amazon.com/terms-and-conditions |

Advice from third-party sites is marked **"verify"** inside the skill.

## Important

- **KDP rules change.** Re-check the live KDP page before relying on a borderline rule.
- **Independent project.** Not affiliated with, endorsed by or sponsored by Amazon. Amazon, Kindle and KDP are trademarks of Amazon.com, Inc. or its affiliates.
- Not legal, tax or financial advice.

## Contributing

Spotted an outdated rule? Open an issue or pull request with a link to the KDP help page that supports the change. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE): free to use, change and share, including commercially.
