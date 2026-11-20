---
name: "kdp-ebook-quality-checklist"
description: "Use when creating, formatting or reviewing a Kindle eBook or paperback for Amazon KDP, to pass content-quality review and avoid rejection (format fit, reflowable EPUB, metadata, covers, links)."
---

# KDP eBook Quality Checklist

Sources read: KDP Guide to Kindle Content Quality (G200952510), Content Guidelines (G200672390), eBook Manuscript Formatting Guide (G200645680), Paperback Submission Guidelines (G201857950), Book setup (G202172740), Timelines (G202173620), ISBN and Imprint (G201834170), Trademark Usage (G9WES4WJAC3GUVSV), all at kdp.amazon.com/en_US/help/topic/<id>. Third-party guides (a SellerSprite article; a Medium "13 step guide" that could not be opened and was known only from a short summary) are marked "verify": KDP pages are authoritative. Re-check the live KDP page if a decision is borderline, since rules change.

## Step 1: Is the book suited to Kindle at all?
Kindle is a reflowable, text-first format. These are NOT suited and may be rejected or removed (KDP blocked a draw-in activity book with this reasoning):
- Books whose main purpose is to let the reader write or color on the pages: puzzle books, blank journals, pattern books, coloring books, drawing/draw-in activity books
- Facing-page translations
Route these to **paperback** (PDF interior, bleed, wraparound cover) and do NOT make a Kindle edition of them.
Prefer Kindle books with substantial original written content: guides, narrative, instructional text, story collections.

## Step 2: Choose the right file format
- Default to a **reflowable EPUB** (or DOCX/HTML). KDP recommends reflowable formats.
- Do NOT build the interior from page images or scans. Entire-scan books may be rejected (readers cannot resize text). Exceptions: manga, comics, children's picture books; small legible image text (captions, formulas, handwritten letters).
- Avoid fixed-layout / slide-style EPUB for ordinary books. Many readers (e.g. SumatraPDF) crop it badly and KDP only suits it to picture-heavy types.
- Do not force the body font. Let the reader's own font and size apply, because KDP's best practice is not to force formatting. Embedded fonts, if used at all, are for headings or decoration only and the text must read fine without them.
- Declare the cover image as cover-image in the package manifest, but do NOT add a cover page to the spine or the table of contents (KDP takes the cover separately and it can show twice). Start the manuscript at the title page.
- Use real headings: part or chapter titles as h1, sub-sections as h2, so the table of contents maps to actual headings.
- Any box with a forced background must also set its own text color, so dark mode never gives white text on a light box. Do not force a body text color.
- Include a logical TOC (nav.xhtml + NCX) and valid metadata. Validate with epubcheck (0 errors) and test in Kindle Previewer.
- When checking a PDF for print, measure margins on the rendered pages. A page wider than the page box makes Chromium shrink everything toward the top-left.

## Step 3: Formatting rules (Critical issues in bold)
- **Do not force body text to bold, italic, underline or hyperlink; do not force text color or background (no forced white text / black background / forced black text on white)**
- **No extra body-text margin padding over 1/4 of the screen width** (keep margins small, e.g. ~5%)
- **No inline page numbers**
- **Primary content must not be landscape unless disclosed on the detail page**
- Do not force alignment or font sizes; use relative units (em, %). Keep standard heading sizes.
- Proper list formatting; consistent paragraph separation (indent or single spacing, not both blanks); no double-spaced paragraphs; no hard page break mid-chapter; no sidebars, footnotes or images interrupting a sentence; no split drop caps.
- Tables only for real tabular data; **cut-off table content is Critical**. Don't use tables for layout.
- Decorative colored boxes are fine if text color stays default-contrast and nothing forces white-on-dark text.

## Step 3b: Manuscript structure (KDP eBook Manuscript Formatting Guide)
- Every chapter title is a Heading 1 (h1), centered; the TOC must be a real, linked, logical table of contents (nav + NCX).
- Paragraphs: either a first-line indent (0.2 in / 5 mm) with 0 pt space before and after and single line spacing, or small single spacing between paragraphs; never both, never double spacing. Tabs and hard returns at the end of every line do not convert.
- Front matter: title page (title and author name), optional dedication, copyright page (for example "Copyright (c) 2026 Author Name. All rights reserved."). Back matter: optional About the Author and bibliography.
- Never include in the manuscript: the cover image, page numbers, running headers or footers, tracked changes, text boxes or shapes used for diagrams (insert real images instead).
- Footnotes need working links both ways (they are converted to endnotes on upload). Drop caps are unreliable outside Kindle Create.
- Use real page breaks only between chapters or sections. External hyperlinks must add real value for the reader.
- If the book was already published as a paperback, reformat from scratch for the eBook.
- Preview in Kindle Previewer (desktop) or the Kindle Create preview, then the Online Previewer at upload. Word route: upload DOC or DOCX. Kindle Create route: publish a KPF.

## Step 4: Content must not be "disappointing"
KDP does not allow:
- Content that is too short, poorly written/translated, or not enjoyable to read
- Content freely available on the web (unless you own it or it is public domain)
- Content sold as a subscription or that sends readers elsewhere for the full text
- Content whose main purpose is advertising/soliciting
- Content not significantly different from another Kindle book, or excessively reused across your own books, or rebranded with big metadata changes
- **Bonus/preview content placed before the main content**
- Companion guides (summaries, study guides, workbooks, analyses of other books) except rare exceptions
- Titles implying a bundle/boxed set unless true; multi-work books must say "Collection"/"Compilation"/"Series" and list all works
Always: keep original, add depth, avoid thin 30-short-item books if possible.

## Step 5: Metadata, cover, links
- Title/subtitle/series/edition must match the file and contain no URLs, keywords, genre labels, promotions, spelling errors or references to other books. Keywords and categories must match the content.
- Cover: sharp, correct size (1600x2560 portrait recommended), not embedded in the manuscript, no ads or words like "free".
- All TOC / Go To / NCX links must work and follow book order; no prohibited external links (non-Amazon eBook stores, data-collection forms, malicious/illegal). Don't put main content behind external links. Do not add disruptive TOC elements to inflate pages read.
- Only supported languages; no unsupported characters (check for boxes/jumbled text in Previewer).
- Check typos, duplicated chapters, missing images/sections, wrong file uploaded.

## Step 6: Disclosures
- AI disclosure (Content Guidelines) covers text, images (cover and interior) and translations. AI-GENERATED content (made by an AI tool) must be disclosed when publishing a new book or republishing an edited one, even if a human edited it heavily. AI-ASSISTED content (you wrote it and AI only edited, refined, error-checked or brainstormed) need not be disclosed. The publisher is responsible for the IP rights of all AI content. Answer honestly; when Claude writes the text or makes the images, the answer is Yes.
- Legal and infringement: no violation of copyright, trademark, brand, privacy or publicity rights; no copyrighted web content unless you own it; companion books (summaries, study guides) of others' works need the owner's written permission outside the U.S.
- Offensive content is not sold: hate speech, child abuse or exploitation, pornography, glorifying rape or pedophilia, terrorism advocacy, other inappropriate material.
- Descriptions must be accurate and not misleading. Amazon may change a book's categories at any time to protect customers.
- Public domain works are allowed, but undifferentiated versions are not if a free version is already in the store; Amazon may ask for proof.
- Translations: credit the translator and the original author in the contributor field; use "Anonymous" if the translator is unknown.
- Enforcement: ML, automation and human reviewers. KDP notifies you if a title is removed and you can appeal; it may also ask for more information before a book goes on sale.
- Review severity levels: Critical = removed from sale until fixed; excessive Distracting/Destructive issues can also remove it; moderate amounts can show a quality warning.

## Step 7: Paperback and print specs (KDP Paperback Submission Guidelines)
- Books with bleed must be a PDF. Without bleed, PDF, DOC, DOCX, RTF, HTML or TXT are accepted. Max file size 650 MB; no emoji or special characters in file names.
- Embed all fonts. Flatten transparency and layers. Remove crop and trim marks, bookmarks, comments, annotations, invisible objects, placeholder text and metadata. No locked or encrypted files, no PDF-creator watermarks or logos.
- Images at least 300 DPI (600 recommended; very high DPI can time out). Minimum font size 7 pt. Lines in charts or tables at least 0.75 pt. Grayscale fills at least 10% for black ink. All pages the same orientation.
- Single pages only: no spreads or 2-up files. Page numbers run sequentially (even on left, odd on right for left-to-right books).
- Page count: minimum 24; KDP rounds up to an even number. Maximums depend on ink, paper and trim (for example B&W white paper: 24 to 828 for most 5 x 8 to 8 x 10 sizes; 24 to 590 for 8.5 x 8.5 and 8.5 x 11).
- Inside (gutter) margin by pages: 24-150 = 0.375 in; 151-300 = 0.5; 301-500 = 0.625; 501-700 = 0.75; 701-828 = 0.875. Outside margin at least 0.25 in without bleed, at least 0.375 in with bleed.
- Bleed is 0.125 in. Bleed interior PDF = trim size +0.125 in wide and +0.25 in tall. Cover width = bleed + back + spine + front + bleed; cover height = bleed + trim height + bleed.
- Spine width per page: white 0.002252 in, cream 0.0025, groundwood 0.00235, color 0.002347. Spine text only above 79 pages, with at least 0.0625 in clearance from the spine edges. Keep anything you do not want trimmed at least 0.25 in from the outside edge. One continuous flattened cover image with fonts embedded.
- Barcode: you may supply one or leave the space; KDP places one on the back cover if you do not.
- Common failures: unflattened layers, locked files, special characters in file names, crop marks, missing pages or excessive blank pages, no title on the front cover, missing barcode space, wrong pagination.
- Order a proof copy before publishing a print book (third-party advice, verify).

## Step 8: Listing, pricing and submission
- KDP form has 3 pages: Details (title, subtitle, author, description, up to 7 keywords, up to 3 categories, KDP Select choice), Content (manuscript, cover, online previewer), Pricing and Rights (territories, royalty plan, price).
- eBook royalty: 70% for list prices from $2.99 to $9.99, 35% outside that range. KDP Select means 90-day Kindle exclusivity (auto-renews unless you opt out). DRM choice cannot be changed after publishing.
- ISBN and imprint: see the "Book setup, ISBN and imprint, timelines" section below (KDP G201834170). A free KDP ISBN shows the imprint "Independently published" and works only on KDP.
- Submission limits (confirmed, G202172740): up to 2 titles created and up to 2 NEW titles submitted per format (eBook, paperback, hardcover) each week; first-time submissions count, including old drafts; updates to submitted titles do not count. Limits reset every Sunday 12:00 AM UTC.
- Review time: see the timelines in the next section. Do not assume a flat 24 to 72 hours.
- Listing mistakes to avoid (third-party advice, verify against KDP metadata guidelines): promotional words like "bestselling" or "free" in titles, HTML tags or excess punctuation in titles, references to other authors, phone numbers, URLs or time-sensitive details in descriptions, asking for reviews in the description, repeating the same generic keywords.
- Print cost = fixed cost + pages x per-page cost; minimum price = print cost / 0.6 for a 60% royalty. Use KDP's own cost calculator for real figures, not examples from articles.
- Unverified, do not rely on: SellerSprite's income, ad-budget, BSR-threshold and Expanded Distribution claims; that low-content books cannot join series or use Expanded Distribution. Check KDP's pages first.

## Book setup, ISBN and imprint, timelines (KDP G202172740, G201834170, G202173620)
Setup rules:
- Bookshelf > + Create > pick the format. Some fields cannot be changed after publishing, so check them first.
- Title, subtitle, author name, series info and ISBN inside the manuscript must match what you enter in KDP.
- eBook, paperback and hardcover link automatically only if author name and title match exactly. Create each format separately.
- No HTML tags in title, subtitle, author, contributors or keywords. The description allows certain HTML.
- The manuscript must match the title and description; the description should convey the main plot, theme or idea. A mismatched eBook manuscript gives an error.
- Enter print options before previewing a paperback or hardcover. A proof copy is optional; you can submit without waiting for it, but order one for a new print book.
- Price and royalty can be changed after publishing.
ISBN and imprint:
- Every format needs its OWN unique ISBN; never reuse one across formats or for a significantly changed edition. ISBN is required for paperback and hardcover; optional for eBooks and low-content books.
- Free KDP ISBN: paperback and hardcover only, works only on KDP, imprint shows as "Independently published".
- Own ISBN: enter the exact same title, author and publisher you registered. KDP checks the imprint against the ISBN agency record (for example Bowker); a mismatch blocks publishing. Imprint and ISBN details are case-sensitive, and even trailing spaces cause errors. No placeholders like "unknown" or "n/a". Imprint max 100 characters.
Timelines (estimates):
- Books and updates generally go live about 3 business days after submission. Processed in order received; contacting support does not speed review.
- Low-content books (journals, notebooks) can take 3 to 4 weeks to review. Plan for this if a coloring or activity book is classed as low-content.
- eBook new publication: detail page and thumbnail up to 72 hours; Look Inside 7 to 8 business days; link to print edition 48 hours to 1 week.
- Paperback/hardcover new publication: detail page up to 72 hours on Amazon.com (up to 5 days on other marketplaces, up to 30 days on Amazon.ca); up to 6 days if the account has no published book yet; back cover 7 to 10 business days; Look Inside 9 to 10 business days; "In stock" up to 72 hours.
- Paperback/hardcover title, subtitle and primary author name can be edited only within 72 hours of initial publication, once the title is no longer In Review. After that a new edition is required, so get these right first time.
- Print list price change: 72 hours to 5 business days. eBook price: 24 hours. Manuscript or cover updates: up to 72 hours.
- Pre-orders (eBook): upload the final manuscript up to 72 hours before release; no changes in the last 72 hours. Print release date: submit the final files at least 5 days before. Review up to 72 hours.
- KDP Select renews every 90 days unless you opt out; Countdown Deals must be scheduled at least 24 hours ahead and run only on Amazon.com and Amazon.co.uk.
- Royalties are paid about 60 days after month-end once the minimum threshold is met.

## Amazon trademarks and badges (KDP Trademark Usage Guidelines, G9WES4WJAC3GUVSV)
Applies to covers, book images, marketing, the Amazon detail page, your website and ads.
- **Never put Amazon logos or trademarks on the cover or any book image** (or anything confusingly similar) without Amazon's approval. This includes the words AMAZON, PRIME and KINDLE, the Amazon Smile design, and badges such as "Amazon's Choice", "Best Seller" and "Top Seller". Do not write "Kindle Edition" or "Best Seller" on a cover.
- Do not use other Amazon logos or trademarks in marketing, including the detail page, without written permission.
- KDP publishers MAY use the official **"Available at Amazon"** badge, and titles enrolled in **Kindle+** may also use the **"Available in Kindle+"** badge, with no extra approval, if they follow these rules. Remove the Kindle+ badge immediately if the title leaves Kindle+.
- Use badges only to say the book is available to buy on an Amazon website (own website, online ads, offline ads). Linking the badge to an Amazon site is allowed.
- Use only the official badge image: do not change proportions, color or font, and do not add or remove elements. Show it in full, with reasonable spacing, on a background that keeps it readable.
- Do not use a badge as part of a sentence. Do not imply Amazon sponsors or endorses you. Do not use a badge to disparage Amazon or in a way Amazon may see as damaging to its reputation.
- Optional license line on material showing a badge: Amazon's trademark is used under license from Amazon.com, Inc. or its affiliates.
- Amazon owns the badges and all its trademarks. Any non-compliant use automatically ends the license for both badges, and Amazon can change the rules or act on misuse. Official files exist for the US, BR, CA, DE, UK, ES, FR and IT. Questions: kdp.amazon.com/contact-us.
- Pinterest/social ads for a KDP book: put the badge on pins and banners only in this approved form, and never fake a bestseller or Amazon's Choice claim.

## Process reminders
1. Decide the right product (Kindle vs paperback) before designing anything.
2. Build reflowable; validate with epubcheck; preview in a narrow portrait viewport and ideally Kindle Previewer.
3. Run this checklist before giving the user upload steps.
4. If rejected, reply to KDP politely and briefly (one-sentence apology, accept, ask what is allowed); never resubmit the same content in a new package.
5. Proofread before submitting: read it aloud or use text-to-speech, or take a break and re-read. Run spellcheck and then check by eye.
6. Mark any guideline from a third-party site as unverified and check the KDP page before applying it.