# Commentary Sources Reference

This is the reference list of commentary series and resources the sermon-research skill draws on. Knowing what these are helps you understand where an insight comes from and whether you want to track down the full source.

---

## Personal Library (Dropbox) — check this first

The pastor keeps a working library in Dropbox at:

**`/Apologetics/Claude/Bible_Study`**

These are the pastor's own copies, so they outrank memory. When the Dropbox connector is available, search this folder before drawing on anything else in this document, and prefer what the books actually say over a remembered summary.

### How to use it

1. **Know the layout.**
   - `Commentaries/` holds one subfolder per series. Inside, files are mostly one per biblical book, named `<Book title> - <Author>` (for example `Commentaries/Pillar Commentary of the New Testament/New Testament/The Epsitle to the Romans - Leon Morris.docx`).
   - `Dictionary/`, `Lexicon/` (`BDAG` for Greek, `HALOT` for Hebrew and Aramaic), `Biblical_Languages/`, `Systematic Theology/` and `Bibles/` hold reference works by type.
   - Three whole-Bible commentaries in `Commentaries/` are split into parts by book range rather than one file per book: *The Preacher's Commentary*, *Believer's Bible Commentary* and *Africa Bible Commentary*. See "The split whole-Bible commentaries" below.
   - `Encyclopedia/` holds the *Zondervan Encyclopedia of the Bible* (revised edition, Moisés Silva, gen. ed.; 5 vols.), split into 24 PDFs. See "The Encyclopedia folder" below.
   - Loose files in the top folder are introductions, surveys and books on method.
   - Ignore `_Inductive Bible Study Worksheet/`. It's a blank template, not a source.
2. **Find the right file.**
   - For a commentary, use the Dropbox `search` tool scoped to `/Apologetics/Claude/Bible_Study/Commentaries` and search for the book name (`Romans`, `Ephesians`, `Judges`). Filenames have typos and shortened titles, so don't rely on exact names. If search misses, `list_folder` the series folder.
   - Many large works are split into parts by alphabet range or page range: Anchor Bible Dictionary (14 parts), Baker Illustrated (9), Nelson's (5), Mounce (5), Vine's (2), Wallace (several), the Zondervan Encyclopedia (24 parts), The Preacher's Commentary (9), Believer's Bible Commentary (7), Africa Bible Commentary (3), the LSB and ESV Prayer Bible. List the folder and open only the part whose range covers the headword or passage. For example, *Justification* is in `Anchor_Bible_Dictionary_Part_07_of_14_J-K.pdf`.
3. **Read only what the passage needs.** Use `fetch` on the matching file, preferring the returned `id:` or `ns:` path. Go to the section covering the passage and read that rather than the whole volume. Files over the connector's text limit may fail to extract; if one does, say so and move on to the next source.
4. **Cite it properly.** Name the author, series and volume, and the section or page heading where the point is found. Paraphrase. Keep any direct quote under 15 words and quote any one book at most once per research brief.
5. **Mark the source.** In the Commentary Insights section, label each view as **(from your library)** when it came from a file you read, or **(from memory, verify)** when it didn't. This tells the pastor what is already checked.
6. **Fall back cleanly.** If the connector isn't connected, the folder can't be reached, or no volume covers the passage, use the series listed below as before and add one line saying the library wasn't used and why.

### What's in the library, by research step

| Research step | Library resources to check |
|---|---|
| 1. Context and background | `Commentaries/`: IVP Bible Background Commentary; Zondervan Illustrated Bible Backgrounds. `Dictionary/`: Evans & Porter, *Dictionary of New Testament Background*; Anchor Bible Dictionary; Baker Illustrated and Nelson's New Illustrated Bible Dictionaries; the IVP dictionaries (*Jesus and the Gospels*, *Paul and His Letters* in two editions, *Later New Testament*, and OT volumes on the Pentateuch, Historical Books and Prophets). Top folder: Carson & Moo, *An Introduction to the New Testament*; Longman, *An Introduction to the Old Testament*; Geisler, *A Popular Survey* of the OT and NT; Gardner (ed.), *New International Encyclopedia of Bible Characters*; Rhodes, *The Key Ideas Bible Handbook*. `Encyclopedia/`: *Zondervan Encyclopedia of the Bible* for any person, place, book of the Bible, custom or historical setting in the passage |
| 2. Key word study | `Lexicon/`: BDAG (Greek), HALOT (Hebrew and Aramaic). These are the first stop for a word's meaning. `Dictionary/`: Mounce, *Expository Dictionary*; Vine's; Longman (ed.), *Baker Expository Dictionary of Biblical Words*. Top folder: Richards, *New International Encyclopedia of Bible Words*. `Biblical_Languages/`: Wallace, *Greek Grammar Beyond the Basics* and *Basics of NT Syntax*; Mounce, *Basics of Biblical Greek*; Pratico & Van Pelt, *Basics of Biblical Hebrew*; Van Pelt, *Basics of Biblical Aramaic*. Also Bullinger, *Figures of Speech Used in the Bible*, and Carson, *Exegetical Fallacies* (check word-study claims against it) |
| 3. Commentary insights | `Commentaries/` series. **Technical:** Baker Exegetical, NICNT/NICOT, Pillar NT, Expositor's Bible Commentary, Tyndale, Eerdmans Commentary on the Bible. **Expository and pastoral:** ESV Expository, NIV Application, Preaching the Word, The Preacher's Commentary, Teach the Text, Understanding the Bible, Life Application, Wiersbe. **One-volume:** Bible Knowledge, Moody, John MacArthur, New Bible Commentary, Believer's Bible Commentary, Africa Bible Commentary. Prefer technical volumes for the main interpretive question and pastoral ones for application angles. Africa Bible Commentary adds a non-Western reading that often sees what Western commentaries miss (family, community, honor, spiritual powers) |
| 4. Cross-references | Beale & Carson (eds.), *Commentary on the New Testament Use of the Old Testament*; Beale, *Handbook on the New Testament Use of the Old Testament* and *CSB Connecting Scripture NT*; Schnittjer, *Old Testament Use of Old Testament* and *How to Study the Bible's Use of the Bible*; *Where to Find It in the Bible* (Anderson; Rose Publishing) |
| 5. Theological themes | `Systematic Theology/`: Grudem, *Systematic Theology* (2nd ed.); Erickson, *Christian Theology* and *Introducing Christian Doctrine*; Geisler, *Systematic Theology* (the four-volume set and the one-volume edition); Oden, *Classic Christianity*. `Encyclopedia/`: the Zondervan Encyclopedia's long doctrinal articles (*Faith*, *Grace*, *Justification* and the like) give a biblical-theology survey that sits between the commentaries and the systematic theologies |
| 6. Thinking prompts and method | Virkler, *Hermeneutics*; Hayes & Holladay, *Biblical Exegesis* (3rd ed.); McQuilkin, *Understanding and Applying the Bible*; Doriani, *Getting the Message*; Bauer and Fuhr, *Inductive Bible Study*; Arthur, *How to Study Your Bible*; Olesberg, *The Bible Study Handbook*; Gibson, *Homiletics and Hermeneutics*; Capill, *The Heart Is the Target*; Womack, *No More Boring Bible Study* |
| Scripture text | `Bibles/`: LSB (2 parts) and ESV Prayer Bible (3 parts). Use these to confirm verse wording in those translations and avoid `[verify wording]` |

### The split whole-Bible commentaries

Three commentaries in `Commentaries/` cover the whole Bible but are split into PDFs by book range. Each part is under 5 MB and extracts cleanly with `fetch`, but the text is far over the connector's response limit, so the result is saved to a file: pull out the `text` field with `jq -r .text` and `grep` for the book or chapter. Open only the part whose range covers the passage.

**The Preacher's Commentary** (Lloyd J. Ogilvie, gen. ed.; Thomas Nelson/Word, 35 vols., NKJV). Folder `The Preachers Commentary/`, files `Preachers_Commentary_Part_<n>_of_9__<first>-<last>_.pdf`. Each biblical book is a volume by a different pastor (for example Stuart Briscoe on Genesis), written as sermonic exposition with outlines, illustrations and application. Each book starts with an Editor's Preface, an Introduction and an outline whose chapter titles name the verse range, for example `3. Disaster in Eden ( 3:1–24 )`. Use it in step 3 for how a preacher handles the passage and in step 6 for application angles.

| Part | Books |
|---|---|
| 1 | Genesis–Numbers |
| 2 | Deuteronomy–2 Samuel |
| 3 | 1 Kings–Esther |
| 4 | Job–Psalms |
| 5 | Proverbs–Isaiah |
| 6 | Jeremiah–Jonah |
| 7 | Micah–Luke |
| 8 | John–Philemon |
| 9 | 1 Thessalonians–Revelation |

**Believer's Bible Commentary** (William MacDonald, ed. Art Farstad; Thomas Nelson, rev. 2016, NKJV). Folder `The Believers Bible Commentary/`, files `Believers_Bible_Commentary_Part_<n>_of_7__<range>_.pdf`. A one-volume verse-by-verse commentary from a Plymouth Brethren, dispensational writer: plain, devotional and strong on the flow of the text. Each book opens with an introduction (place in the canon, authorship, date, background, theme) and an outline, then the commentary. Note its dispensational reading on prophecy, Israel and the church when it differs from the church's tradition.

| Part | Range |
|---|---|
| 1 | Front matter–2 Kings |
| 2 | 1 Chronicles–Psalms |
| 3 | Proverbs–Malachi, and the New Testament introduction |
| 4 | Gospels (Matthew–John) |
| 5 | Acts–Colossians |
| 6 | 1 Thessalonians–Revelation |
| 7 | Supplements: people, places and maps |

**Africa Bible Commentary** (Tokunboh Adeyemo, gen. ed.; WordAlive/Zondervan, 2006; foreword by John Stott). Folder `Africa Bible Commentary/`, files `Africa_Bible_Commentary_Part_<n>_of_3__<range>_.pdf`. A one-volume evangelical commentary by African scholars. Book headings are in capitals on their own line (`GENESIS`); each book ends with the contributor's name and a "Further Reading" list. Short topical articles in capitals (for example `NEW FAMILY RELATIONSHIPS`, `AUTHORITY AND THE BIBLE`) apply the text to issues in African life and are worth checking in steps 5 and 6. It also has essays on the Pentateuch, wisdom literature, the prophets, the intertestamental period and principles of interpretation, and a glossary.

| Part | Range |
|---|---|
| 1 | Front matter–Esther (includes the Pentateuch introduction) |
| 2 | Job–Malachi (includes the intertestamental period) |
| 3 | New Testament–Glossary |

Cite these like any book, naming the volume's author for The Preacher's Commentary and the contributor for the Africa Bible Commentary: for example, Stuart Briscoe, *Genesis*, The Preacher's Commentary (Nashville: Thomas Nelson). Name the PDF part only in the "Verify Before Preaching" list.

### The Encyclopedia folder

`/Apologetics/Claude/Bible_Study/Encyclopedia/` holds the *Zondervan Encyclopedia of the Bible*, revised full-color edition (Moisés Silva, general editor; Merrill C. Tenney edited the original). It is the library's largest single reference work: signed, evangelical articles with bibliographies, covering every person and place named in Scripture, each book of the Bible, archaeology, customs, and major doctrines.

**When to use it.** Reach for it in step 1 (Context and background) for any proper name, place, people group, custom, object or institution in the passage, and for the introduction to the biblical book being preached (authorship, date, setting, structure). Use its doctrinal articles in step 5 (Theological themes). Its book articles also list the major commentaries, which helps when the `Commentaries/` folder has no volume on that book. For a word's meaning, BDAG and HALOT in `Lexicon/` still come first.

**Finding the right part.** The five volumes are split into 24 PDFs named `Zondervan_Encyclopedia_Vol<N>_Part_<n>_of_<m>__<first>-<last>_.pdf`, where the end of the name is the alphabetical range of headwords in that part:

| Volume | Parts and headword ranges |
|---|---|
| Vol. 1 (A–C) | 1 A–Antipatris · 2 Anxiety–Athenobius · 3 Atroth–Bokeru · 4 Bor Ashan–Church · 5 Church–Cyrenius |
| Vol. 2 (D–G) | 1 D · 2 E–Essenes · 3 Essenes–F · 4 G |
| Vol. 3 (H–L) | 1 H–Hoshea · 2 House–Jehoshaphat · 3 Jehosheba–Jogbehah · 4 Johannine–K · 5 L |
| Vol. 4 (M–P) | 1 M–Mijamin · 2 Mikmash–N · 3 O–Pergamum · 4 Perida–Python |
| Vol. 5 (Q–Z) | 1 Q–Romamti-Ezer · 2 Rome–Secacah · 3 Secundus–Sostratus · 4 Stair–Thebez · 5 Theodotion–V · 6 W–Z |

Pick the part from this table, or `list_folder` the Encyclopedia folder if the names have changed, then `fetch` only that one part. An article that falls on a boundary (*Church*, *Essenes*) may start at the end of one part and continue in the next. Each part is under 5 MB, but the extracted text is far over the connector's response limit, so the result is saved to a file: pull out the `text` field with `jq -r .text` and `grep` for the headword. Headwords begin a line in the form `Exodus, Book of.` or `Faith.`; cross-references inside articles are in SMALL CAPITALS. Each article ends with a bibliography in parentheses and then the contributor's name in capitals (for example `A. A. MACRAE`).

**How to cite it.** Give the contributor, the article title and the volume: for example, A. A. MacRae, "Exodus, Book of," in *The Zondervan Encyclopedia of the Bible*, rev. ed., ed. Moisés Silva (Grand Rapids: Zondervan, 2009), vol. 2. Name the PDF part only in the "Verify Before Preaching" list, where it tells the pastor which file to open. Mark material from it **(from your library)**, paraphrase, and follow the same quoting limits as every other book.

The library changes. If a file or folder isn't listed here, it still counts: anything inside `/Apologetics/Claude/Bible_Study` is fair to use.

---

## Academic Commentaries

These series are written primarily for scholars, seminary students, and pastors who want maximum exegetical depth. They engage the original languages, text-critical issues, and interact with a wide range of scholarly positions.

| Name | Publisher | Description | Access |
|---|---|---|---|
| Word Biblical Commentary (WBC) | Zondervan / HarperCollins | Verse-by-verse commentary series from evangelical scholars. Engages Hebrew and Greek extensively. One of the most thorough academic series available for both Testaments. | Paid. Available in Logos, Wordsearch, and print. |
| New International Commentary on the New Testament (NICNT) | Eerdmans | Long-running academic series with strong evangelical grounding. Authors include Gordon Fee, F.F. Bruce, and Leon Morris. Excellent on theology and background. | Paid. Print and Logos. |
| New International Commentary on the Old Testament (NICOT) | Eerdmans | Same series as NICNT, covering the Old Testament. Reliable scholarship with pastoral awareness. Strong on historical context. | Paid. Print and Logos. |
| Baker Exegetical Commentary on the New Testament (BECNT) | Baker Academic | Technical commentary series with detailed grammatical analysis. Uses transliterated Greek throughout, making it accessible to pastors with limited Greek training. | Paid. Print and Logos. |
| Pillar New Testament Commentary | Eerdmans | Aimed at ministers and serious students. Academically rigorous but written with preaching in mind. Contributors include D.A. Carson and Andreas Kostenberger. | Paid. Print and Logos. |
| New American Commentary (NAC) | B&H | Evangelical series covering both Testaments, written for pastors as well as scholars. Published by the Southern Baptist publishing house and widely used in Baptist churches. Daniel Block's Judges, Ruth volume is a standout. | Paid. Print and Logos. |
| Apollos Old Testament Commentary | IVP / Apollos | Newer evangelical Old Testament series with careful attention to the Hebrew text and to how each passage is used in the rest of Scripture. | Paid. Print and Logos. |
| Kregel Exegetical Library | Kregel | Detailed evangelical commentaries, strong on the Old Testament (Allen Ross on Psalms, for example). Technical but readable. | Paid. Print and Logos. |

---

## Pastoral Commentaries

These series are written primarily for preachers. They engage the text seriously but prioritize application and sermon development over technical language debates.

| Name | Publisher | Description | Access |
|---|---|---|---|
| NIV Application Commentary (NIVAC) | Zondervan | Structured in three sections per passage: original meaning, bridging contexts, and contemporary significance. Built for preaching application. Wide coverage of both Testaments. | Paid. Print and Logos. |
| Tyndale Commentaries (TOTC and TNTC) | IVP | Compact single-volume commentaries on every book of both Testaments. The quickest reliable read on what a passage means and where the debates are. | Paid. Print and Logos. |
| Focus on the Bible | Christian Focus | Expository commentaries for preachers, including Dale Ralph Davis's Old Testament narrative volumes (Joshua, Judges, Samuel, Kings), which are among the most useful for preaching hard narrative. | Paid. Print. |
| BE Series (Wiersbe) | David C. Cook | Warren Wiersbe's accessible, illustration-rich commentary series. Written in plain English. Better for devotional context and illustration ideas than for technical exegesis. Strong for lay-level explanation. | Paid. Print. Some titles in digital platforms. |
| Preaching the Word (Crossway) | Crossway | Edited by R. Kent Hughes. Expository sermon commentaries. Excellent for seeing how a skilled preacher has worked through a text. Not verse-by-verse analysis but full sermon-level treatment. | Paid. Print and Crossway website. |
| The Preacher's Commentary | Thomas Nelson / Word | Lloyd Ogilvie's 35-volume series, one book per volume, each by a working pastor. Sermonic exposition with outlines and illustrations, based on the NKJV. In the pastor's library. | Paid. Print and Logos. |
| Christ-Centered Exposition (CCE) | B&H Academic | Series designed to help preachers see the gospel thread through every passage. Contributors include David Platt and Tony Merida. Useful for connecting any text back to Christ. | Paid. Print and Logos. |

---

## Single-Volume Reference Works

These are reference books rather than commentary series. They are used to answer specific background questions quickly rather than provide sustained verse-by-verse treatment.

| Name | Publisher | Description | Access |
|---|---|---|---|
| IVP Bible Background Commentary: New Testament | IVP Academic | Craig Keener's compact guide to cultural and historical context for every New Testament passage. The single most useful reference for background questions most pastors face. | Paid. Print and digital. |
| IVP Bible Background Commentary: Old Testament | IVP Academic | Covers cultural, archaeological, and historical context for the Old Testament. Co-authored by John Walton, Victor Matthews, and Mark Chavalas. | Paid. Print and digital. |
| Believer's Bible Commentary | Thomas Nelson | William MacDonald's one-volume verse-by-verse commentary on the whole Bible. Devotional, plain-spoken and dispensational. In the pastor's library. | Paid. Print and digital. |
| Africa Bible Commentary | WordAlive / Zondervan | One-volume commentary by about 70 African evangelical scholars, edited by Tokunboh Adeyemo, with topical articles applying Scripture to African life. In the pastor's library. | Paid. Print and digital. |
| Zondervan Illustrated Bible Backgrounds Commentary | Zondervan | Two separate sets covering Old and New Testaments. Full-color archaeological photos, maps, and cultural notes. Particularly strong for visual learners and teaching series. | Paid. Print and Logos. |

---

## Digital Tools and Platforms

These are platforms and tools that aggregate multiple commentaries or provide original language resources directly. Most pastors use at least one of these.

| Name | Platform | Description | Free or Paid |
|---|---|---|---|
| Blue Letter Bible | blueletterbible.org | Free web tool for word studies, interlinear text, lexicons (Strong's, Thayer's, BDB), and commentary excerpts from Matthew Henry, Jamieson-Fausset-Brown, and others. The fastest free option for original language lookups. | Free |
| Bible Hub | biblehub.com | Free interlinear Bible, original language concordances, parallel translations, and brief commentary excerpts. Strong for comparing translations side-by-side quickly. | Free |
| Logos Bible Software | logos.com | The most comprehensive digital Bible study platform. Aggregates hundreds of commentaries, lexicons, and reference works with cross-linking. Significant investment but the standard tool for serious study. | Paid. |
| Accordance Bible Software | accordancebible.com | Strong alternative to Logos. Better performance on Mac. Deep original language tools and a large library. Common in academic and seminary settings. | Paid. |

---

## How This Skill Uses These Sources

The sermon-research skill reads the pastor's Dropbox library first (see the top of this document) and summarizes what those volumes actually say on the passage. For anything not in the library, it draws on the positions of commentators from the series above. A position marked **(from memory, verify)** is a summary of that scholar's overall reading, so treat it as a starting point and check it against the book before you quote or rely on it.

If you have access to specific commentaries through Logos, Blue Letter Bible, or print, reading the original source after reviewing the research summary is always worth the time. The goal of this reference document is to give you a map so you know what is out there and where to go deeper.
