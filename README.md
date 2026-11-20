# Amazon KDP Quality Checklist

**A free, open-source Claude skill that checks your Kindle eBook or KDP paperback before you upload it, so it passes Amazon's review the first time.**

Built from real publishing work: a Kindle book that went live, a draw-in book that KDP blocked as "unsuited to Kindle", and a coloring paperback prepared to print spec. Every rule here is summarized from Amazon KDP's own help pages, with the topic IDs listed so you can check them yourself.

---

## What it helps you avoid

- A coloring, puzzle or journal book **blocked** because it was uploaded as a Kindle eBook
- An EPUB that looks **cropped, tiny or split** on phones (fixed-layout / landscape slides)
- **Critical formatting issues** that pull a book from sale: forced colors, inline page numbers, cut-off tables
- Print files rejected for **margins, bleed, spine width or cover size**
- Titles that **lock** 72 hours after publishing with a typo in them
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

Advice from third-party sites is marked **"verify"** inside the skill.

## Important

- **KDP rules change.** Re-check the live KDP page before relying on a borderline rule.
- **Independent project.** Not affiliated with, endorsed by or sponsored by Amazon. Amazon, Kindle and KDP are trademarks of Amazon.com, Inc. or its affiliates.
- Not legal, tax or financial advice.

## Contributing

Spotted an outdated rule? Open an issue or pull request with a link to the KDP help page that supports the change. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE): free to use, change and share, including commercially.
