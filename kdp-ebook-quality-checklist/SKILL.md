---
name: "kdp-ebook-quality-checklist"
description: "Use when creating, formatting or reviewing a Kindle eBook or paperback for Amazon KDP, to pass content-quality review and avoid rejection (format fit, reflowable EPUB, metadata, covers, links)."
---

# KDP eBook Quality Checklist

Sources read: KDP Guide to Kindle Content Quality (G200952510), Content Guidelines (G200672390), eBook Manuscript Formatting Guide (G200645680), Paperback Submission Guidelines (G201857950), Book setup (G202172740), Timelines (G202173620), ISBN and Imprint (G201834170), Trademark Usage (G9WES4WJAC3GUVSV), Metadata Guidelines for Books (G201097560), IP Rights FAQ (G200672400), Bonus Content (G202018960), KDP Categories (G200652170), Low-Content Books (GGE5T76TWKA85DJM), Create a Paperback Cover (G201953020), Fix Paperback and Hardcover Formatting Issues (G201834260), Groundwood Paper (G99WKT9FARBGHBJF), Cover Studio (GZCSY2RL5G699Y4D), all at kdp.amazon.com/en_US/help/topic/<id>. Third-party guides (a SellerSprite article; a Medium "13 step guide" that could not be opened and was known only from a short summary) are marked "verify": KDP pages are authoritative. Re-check the live KDP page if a decision is borderline, since rules change.

## Step 1: Is the book suited to Kindle at all?
Kindle is a reflowable, text-first format. These are NOT suited and may be rejected or removed:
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

### Coloring, activity and low-content paperbacks
- **Never pad to reach the 24-page minimum.** Repeating the same activity, rating or blank page after every picture reads as filler. Every page must be unique, useful content.
- **Enough unique art:** plan at least 30 to 50 different illustrations for a kids' coloring book. Below about 25 unique pages, do not publish; add art first.
- **Not generic:** mass-produced AI art in a crowded theme (cute princesses, generic animals) looks like thousands of existing books. Give it a clear unique angle, a consistent original style and a real purpose (story, learning goal, skill level).
- **Source and rights:** confirm where every image came from. Never use free printables, Pinterest pins or web images, even edited or upscaled ("content freely available on the web"). Confirm the image tool's license allows commercial use, and disclose AI images.
- **Upscaled low-resolution art** can pass the 300 DPI check but still look soft; prefer art made at print size.
- **Price must match value:** do not price a thin book like a full one.
- **Before building, refuse to proceed** if the source has too little unique content; tell the user what is missing instead of making it fit the page count.

### If a title is blocked for "disappointing customer experience"
- The email cites the Terms and Conditions; KDP decides what it accepts "in our sole discretion" (Terms 5.1.3) and usually does not say which rule failed.
- Reply only to ask which issue to fix, or to correct a genuine error. Do not resubmit the same or lightly changed content as a new title.
- Two or more blocked titles raise account risk: Amazon may suspend or terminate an account if it has concerns about account activity (Terms 3). Slow down and only submit books with substantial original content.

## Step 5: Metadata, cover, links
- Title/subtitle/series/edition must match the file and contain no URLs, keywords, genre labels, promotions, spelling errors or references to other books. Keywords and categories must match the content.
- **Every author and contributor entered in KDP must also appear on the cover and title page**, and vice versa. Do not add a co-author only in the KDP form. Metadata must be current, complete and accurate (Terms 5.1.2).
- KDP's own words: "The title, subtitle, author name, and series information on your cover should match the corresponding metadata fields" (Metadata Guidelines). Interior and cover must "exactly" match the book details, "including minor ones" (e.g. John T. Smith vs J.T. Smith), everywhere they appear: cover, title page, copyright page, headers (Fix Formatting Issues). A name listed only in the KDP form is a mismatch.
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
- Spine width per page: white 0.002252 in, cream 0.0025, groundwood 0.00235, premium color 0.002347, standard color 0.002252. Spine text only above 79 pages, with at least 0.0625 in clearance from the spine edges. Keep anything you do not want trimmed at least 0.25 in from the outside edge. One continuous flattened cover image with fonts embedded.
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

## KDP Help Center rules (read live in November 2026)
### Metadata Guidelines for Books (G201097560)
- Title field: only the real title exactly as on the cover. Prohibited: repeated generic keywords ("notebook", "journal", "gifts", "books"), references to other titles/authors, unauthorized trademarks, implying someone contributed who did not, sales rank ("bestselling"), promotions ("free"), punctuation-only, placeholders ("unknown", "n/a", "none"), HTML.
- Title + subtitle must be under 200 characters; subtitle follows the same rules. Print books must show the title on the front cover or spine.
- Multiple stories in one book: title and cover must say "Collection", "Compilation" or "Series"; list every story in the metadata; series stories in order.
- Series: low-content and public domain books cannot form a series.
- Description must NOT contain: phone numbers, addresses, emails or URLs; reviews, quotes or testimonials; requests for reviews; ads or promotional material; time-sensitive info; price, availability or ordering info; spoilers; keyword lists.
- Author: pen names allowed if they do not mislead; avoid names similar to popular authors. Contributors: only people who actually worked on that book; no keywords in contributor fields. Translations must credit translator and original author.
- Publisher field (eBook): no other publishing company, no Amazon, Kindle or KDP, no websites.
- Keywords: 2 to 3 word phrases that describe the book's central content; never other authors or books, "bestselling", "free", unrelated terms or HTML. KDP "does not tolerate" misleading keywords or categories.
- Covers must not closely resemble another book's layout, color scheme, fonts or images.
- ISBN required for paperback and hardcover except low-content books; an ISBN printed in the manuscript must match the one entered.
### Reading age and categories (G200652170)
- For Children's categories, the reading age MUST be one of: **0-2, 3-5, 6-8, 9-12**. Teen and YA: 13-17. Do not use ranges like "4-8" or "3-8". A children's book without a proper reading age may not appear in children's categories.
- Pick up to 3 accurate categories; KDP may remove or change inaccurate ones.
- Answer the "sexually explicit images or title" question; Yes removes the book from children's categories.
### Low-content vs activity books (GGE5T76TWKA85DJM)
- Low-content = minimal, repetitive pages meant to be filled in: notebooks, planners, journals, log books, coupon books, templates. You MUST tick the Low-content box for these or the book is rejected. They cannot use a free KDP ISBN, Expanded Distribution or series.
- Coloring and puzzle books are NOT low-content: KDP expects activity books not to repeat the same content on each page. Children's books are not low-content.
- Low-content and activity books (coloring, puzzles) may take 3 to 4 weeks to review.
### Bonus content (G202018960)
- Bonus content (previews, extra stories) goes at the END, is listed in the table of contents, and is no more than about 10% of the book. No disruptive links or promises of gifts or rewards. Translated content must be high quality, not machine generated.
### Paperback cover (G201953020)
- One PDF: back cover, spine and front cover as one image; recommended under 40 MB. Bleed 0.125 in on all outside edges. Spine width: white 0.002252 in/page, cream 0.0025, premium color 0.002347, standard color 0.002252.
- Spine text only with at least 79 pages (80 in Cover Creator/Studio), 0.0625 in from spine edges; spine text on a thinner book gets the cover rejected.
- Cover text at least 0.125 in inside the trim and at least 7 pt; no front or back text into the spine. Borders not recommended; if used, at least 0.25 in inside the trim.
- Images at 100% size, flattened, at least 300 DPI; CMYK recommended; no spot colors, avoid mixing color spaces and embedded color profiles.
- Barcode: KDP places it in a 2 x 1.2 in white box at the lower right of the back cover; keep that area empty.
- Checklist: flatten transparencies, embed fonts, remove crop marks, color bars and template text, no file security.
### Print review and common fixes (G201834260)
- Two checks: the automatic Print Previewer (errors block submission; review every warning) and a MANUAL review after submission.
- Images: "don't enlarge them because this will decrease the resolution". Upscaling small art does not create real detail; a manual reviewer can still see soft or blurry images. Make art at print size.
- Blank pages: no more than 4 consecutive blank pages at the start or middle, no more than 10 at the end.
- Page numbers sequential: even on left, odd on right. No template placeholder text anywhere.
- Fonts must allow embedding; avoid variable fonts that print as Type 3; use static TTF/OTF.
### IP rights (G200672400)
- You must hold publishing rights for everything uploaded; uploading content you do not have rights to can mean rejection, removal, account impact and loss of royalties. A copyright page does not prove rights. KDP may ask for documentation and usually replies within 5 business days.
- One account only: if a book was published through another KDP account, close or merge that account.

### Groundwood paper (G99WKT9FARBGHBJF)
- A third paper option beside white and cream, for black-and-white paperbacks in all trim sizes; higher opacity and textured feel suit novels and text-heavy books. Eligible books show a green leaf banner on the Bookshelf.
- NOT for heavy ink coverage (coloring books, image-heavy pages): ink can show through, and KDP may switch the paper to white or cream.
- Printing cost per page is about 5% lower than white or cream (black and white). Spine per page: groundwood 0.00235 in. Books over 350 pages (from cream) or 525 pages (from white) need a cover spine update when switching.
- Do not copy Amazon's environmental claim about groundwood into your description, cover or interior.
- Switching paper on a live book: Edit Paperback Content > Print Options; status goes In Review > Publishing > Live. A proof ordered right after a change may come from older inventory.
### Cover Studio (GZCSY2RL5G699Y4D)
- KDP's free in-browser cover tool (replacing Cover Creator, rolling out in stages): 50+ genre templates, stock images pre-licensed for commercial use on the cover, layers, live Checks panel. Launch from Bookshelf > ... > Edit book content > Book Cover > Launch Cover Studio.
- Print covers include front, spine and back, with spine width calculated automatically. eBook covers are front only, 1600 x 2560 px recommended.
- Images: 300 DPI recommended; **below 200 DPI is not accepted**. Upload JPG, PNG or TIFF. Paperback and hardcover need 0.125 in bleed on all sides.
- Backgrounds and images must extend to every edge of the canvas. An image that stops at the trim line or the safe zone leaves a white border and the cover can be rejected.
- Keep critical content inside the red dotted safe zone. All text at least 7 pt (Auto-fix available). Spine text only with at least 79 pages (80 in Cover Creator/Studio per the cover guide).
- Checks panel: Errors block submission; Warnings allow submission but the cover may be rejected in review, so fix every warning.
- No auto-save: use Save as draft. Not available on kdp.amazon.co.jp, and some languages are unsupported.

## Account-risk rules
- After ANY block, do not submit another book in the same niche or with the same kind of content for several weeks. Change direction.
- After two or more blocks, pause new submissions and reply to KDP asking which part caused the issue before trying again.
- AI-illustrated children's books (princess, animals, bedtime) are among the most crowded and most scrutinized KDP categories. Treat them as high risk even with an original story: art must be high resolution, consistent (same character look on cover and inside), and clearly better than mass-produced books.
- Never "rescue" weak source material with layout work. If the art is low resolution, inconsistent, or contains garbled or extra text, the art must be redone, not upscaled or cropped.
- Strongest path for a new or flagged account: original, text-based, genuinely useful books (guides, how-to, workbooks for a real need).

## Mandatory pre-submission gate (answer every line YES before telling the user a book is ready)
1. Enough original, substantial content that a buyer would not feel shortchanged? No padding or repeated pages?
2. Right format (Kindle eBook vs paperback) for the book type?
3. Every name in KDP's Author and Contributor fields appears on the cover AND title page, spelled exactly the same? No extra names?
4. Title and subtitle identical on the cover, title page and KDP form; under 200 characters; no banned words?
5. Reading age is one of KDP's ranges (0-2, 3-5, 6-8, 9-12, 13-17)?
6. All images made at 300+ DPI at their printed size (not upscaled), consistent, with no text baked into pictures?
7. Rights confirmed for all text and images; AI-generated content disclosed?
8. Description accurate, with no URLs, reviews, prices or promotions; keywords and categories accurate?
9. Account check: has a book in this niche been blocked recently? If yes, do not submit.
If any answer is NO or unknown, the book is NOT ready. Say so plainly.

## KDP Terms and Conditions (kdp.amazon.com/terms-and-conditions, updated October 21, 2026)
The binding agreement behind every rule above. Key points:
- **One account only.** Accurate legal name, address, tax and payment details, kept up to date. If Amazon terminates an account you must not open a new one; royalties through a new account are not owed (4.2, 5.4.8).
- **Account security:** you are responsible for everything done in your account; do not let others use it or use theirs (4.3).
- **Content must comply when submitted.** If you find it does not, unpublish it or republish a compliant version (5.1.2). No advertising or promotional content inside books (5.1.2).
- **Amazon may reject any book at its sole discretion** and may ask for proof of rights; answer accurately and promptly (5.1.3). Amazon may edit metadata, descriptions, images or remove cover art (5.1.2).
- **Rights warranties:** you must hold all rights before delivery; nothing may infringe copyright, trademark, publicity or privacy rights; you must not manipulate or misuse KDP. You indemnify Amazon for breaches (5.8).
- **Royalties at risk:** for a breach of warranties or Content Guidelines, Amazon owes no royalties for that book and can claw back paid ones; on termination for breach, unpaid royalties are forfeited; fraud or manipulation lets Amazon withhold permanently (5.4.8).
- **Royalties are paid about 60 days after month-end**; list price changes take effect within 5 business days (5.3.1, 5.4.2). Payment disputes must be raised within 6 months of the statement (5.4.7).
- **Withdrawal:** unpublish with 5 business days notice; prior buyers keep access (5.1.4).
- **Confidentiality:** do not publicly disclose your communications with Amazon or KDP sales data without permission (7). Keep KDP emails and sales numbers out of public repos, posts and guides.
- **KDP Select:** the eBook (and any substantially similar book) must be exclusive in digital format for each 90-day term; auto-renews unless you opt out; up to 5 free-promotion days per 90 days; public domain or non-exclusive content cannot enroll; manipulated reads forfeit royalties (Addendum A).
- **Pre-orders:** up to 365 days ahead; lowering the price during pre-order can lower the price charged to earlier pre-orders (Addendum B).
- Terms can change; changes to royalties or grant of rights take effect 30 days after notice (2.2). Disputes go to binding arbitration (10.1).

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
7. Content first, format second: before any formatting work, judge whether the book has enough unique, original, valuable content to satisfy a buyer. If not, stop and say so. Passing the technical specs does not mean the book will be accepted.
8. Keep a record of blocked titles and why; never repeat the pattern that caused one.
9. Run the Mandatory pre-submission gate before saying "ready to publish", and never call a book "worth publishing" without weighing the account's block history.
10. Read the live KDP help page (in a browser if available) when a rule matters; help pages change.