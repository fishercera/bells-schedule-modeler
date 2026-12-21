# Bell Schedule Modeler

A single-page, self-contained HTML tool for modeling and comparing school bell schedules. Open `index.html` in a browser (keep `starter-models.js` next to it); there is nothing to build or install.

## Contents

| Path | What it is |
|---|---|
| `index.html` | The app. |
| `starter-models.js` | The models the app starts with when nothing is saved in the browser (see [Starting models](#published-version)). Made by `build_artifact.py`; don't edit it by hand. |
| `starter-history.json` | Hashes of every starting model from before the page tracked versions, so that copies people saved back then can be recognized (see [Starting models](#published-version)). It never needs changing. |
| `school-models/` | Schedule models for 14 peer schools, as JSON the app can import. Rebuilt from `build_models.py`. See [`school-models/README.md`](school-models/README.md) for the rules and per-school choices. |
| `Hotchkiss_Proposals/` | Hotchkiss schedule models, also importable JSON: the current schedule (status quo) and four proposals (block waterfall; block waterfall (60-Min); block waterfall with a morning flex; block waterfall minimizing back-to-back class). Each has a 2-hour Co-curricular block (its own type, not class time) starting 5 minutes after the last block on Monday, Tuesday, Thursday and Friday of both weeks. |

## Using the models

Open `index.html`, click **Import**, and choose either `school-models/all-schools.json` (every school at once) or a single school's file, or one of the Hotchkiss proposals.

The school models are export version 1. The app now exports version 4. Version 2 added each model's own types (with default lengths and a "counts as class time" flag) and notes on types, blocks and single placements; version 3 added student groups; version 4 adds blocks each student attends only some meetings of. Older files still import with the same totals:
- each model gets Class, Lunch and Other, plus Advisory and Break only if one of its blocks uses them, and each type takes the most common length among its blocks;
- each model gets the four default student groups, with every block for all students;
- every block counts every meeting.

## Splits

A split can have up to 8 lanes. A day with more than 4 lanes in a split gets a wider column (about 30 px per lane on screen, and a share of the PDF page in proportion to its lanes), so the week sheet may scroll sideways. Exported files with more than 4 lanes lose the extra lanes if imported into an older copy of the app.

Click a split's ≡ tab to open **Split options**. Its lane list shows each lane's blocks, left to right. **◀** and **▶** move a lane left or right, for example to make Lane 3 into Lane 2. Lane order only changes how the split is drawn (on screen and in the PDF): lanes are alternatives, so no total changes. Each row also has **Keep only** and, with more than two lanes, **Remove**.

**Matching blocks are drawn once.** When neighboring lanes hold the same block at the same start and end times (and the same note for that day, or none), the calendar and the PDF draw it as one wide block across those lanes. This is display only: each lane still has its own placement, so totals are counted exactly as before. Clicking (or dragging) a merged block picks the copy in the lane under the pointer and shows the copies separately again while it's selected. Changing one copy's time or length makes them stop matching, so they're drawn separately.

## Types

Every model has three fixed types, **Class**, **Lunch** and **Other**, which can't be renamed or deleted. A new model starts with only those three. Every other type, including Advisory and Break in older models, belongs to that model and can be renamed or deleted; deleting one moves its blocks to a type you pick (Other by default).

**Flex isn't class time.** A block of a class-time type with "Flex" in its name is left out of class time everywhere: the week and day headers, the Class time panel, targets, Compare, the CSV files and the PDF. Some models have daily flex and some have none, so counting it made their totals uneven. Flex has its own group in the Class time panel, and its blocks have a dashed edge like other blocks that aren't class time.

## Colors

A block's color is one of 24: 12 hues, each in a light and a deep tone. The color picker in the block editor shows the light row above the deep row. A new block takes the first color the model hasn't used. In the starting models, a block name has the same color in every model, and no two blocks in a model share a color. Block 1-7 (and A-F) are light, and "1 Flex" to "7 Flex" are the deep tone of their class block's hue. The tone is saved in the model file as `tone` (0 light, 1 deep); a file without it opens as light.

## Student groups

Some blocks are only for some students, such as a Senior class meeting or Prep Human Development. Each model has its own student groups, listed in the **Student groups** panel:

- **Defaults:** a model starts with **Prep, LM, UM and Senior**, each ticked as a grade. You can rename or delete them.
- **Your own groups:** add plain groups, such as Athlete or Musician. Leave **Is a grade** unticked for groups that cut across grades.
- **Combined groups:** add groups such as Underclassmen = Prep + LM.

A block is for **All students** unless you tick groups under **Who attends** in its settings. Tagging a block with a combined group makes it for every member. A block for only some groups shows a short group label and a corner tab on the calendar, and its hover card says who it's for.

### How a group's totals are worked out

- **Each plain group:** its day is the blocks for all students plus the blocks tagged for it.
- **Skipped blocks:** a block it skips counts as **Free time**, not passing time. Passing periods stay passing.
- **Splits:** a group is in the lanes holding a block tagged for it. Failing that, it's in the lanes with a block it attends, or with no tagged block at all. If every lane holds only blocks tagged for other groups, it isn't in the split, and the split's full length is Free time for it.
- **Transitions and the longest run:** these count only the blocks the group attends. A free stretch of 30 minutes or more ends a run.
- **Combined groups:** the total is the lowest to highest of the members. **All students** is the lowest to highest of the groups ticked as grades. With no grades, All students counts every block as if it were for everyone.
- **Blocks only some students have:** a block that only some groups (or some lanes) have counts only the students who have it, and is marked ◐.

With nothing tagged, every group's totals equal the totals before groups existed.

### Where to see them

- **Ledger and week headers:** these show All students.
- **Compare:** shows All students.

## Compare

Compare shows class time (weekly averages, plus the fewest and most times a class block meets in a week) and transitions (the weekly average) and four worst-case measures for all students. Pick the models to compare with the checkboxes at the top; differences are against the first one picked. Each label marked ⓘ has an explanation: hover over it with a mouse, or tap it on a phone or tablet.

**Weekly Average (Total)** (class time) and **Transitions (Weekly Average)** are the two-week total divided by 2. Class time leaves out flex blocks. Minutes are rounded to whole minutes, and transitions show halves, like 43.5. The worst-case measures aren't affected.

**Weekly Average (Per Class)** (class time) is how many minutes a class meets in an average week: each class block's two-week time divided by 2, averaged over the classes. A class is a class-time block other than a flex block, which isn't a class of its own, so flex time is left out. Saturday classes count at their full scheduled time in this row. Hover over the label for the same note.

**Adjusted for No Class Saturdays (Total)** is the weekly average class time with Saturday class time counted at 40%. Around 60% of Saturdays in a year have no classes or other blocks, so a Saturday's scheduled time overstates what students get. The adjusted figure takes 60% of both Saturdays' class time off the two-week total, then halves it. A model with no Saturday classes shows the same number as its weekly average.

**Adjusted for No Class Saturdays (Per Class)** is Weekly Average (Per Class) with each class's Saturday minutes counted at 40%: 60% of a class's minutes on the two Saturdays come off its two-week time, then the classes are averaged as above. A model with no Saturday classes shows the same number as Weekly Average (Per Class). Both Adjusted rows carry a hover note: it is an approximation based on the Academic Life Office's estimate that classes are held on 40% of Saturdays, it doesn't account for other schedule changes like moving Saturday classes to different days, and the AL Office has more accurate numbers.

**Transitions** are the times in a student's path that one block ends and another begins. They ignore passing periods, break blocks, flex blocks, lunch blocks, co-curriculars, and blocks students aren't required to attend (e.g., faculty meeting or extra help blocks).

- Passing time doesn't count: the gap between two blocks doesn't matter.
- A Break is a block whose type is named Break. "Block A, Break, Block B" is one transition, A to B.
- A flex block is any block with "Flex" in its name, whatever its type. "Block F, Flex, Block B" is one transition, F to B.
- A lunch block is one whose type or name is Lunch. A co-curricular block is one whose type or name is Co-curricular.
- A block students aren't required to attend is one tagged for other student groups (a faculty meeting), so students don't count it. A block with no tag counts, even if few students go to it, so tag a block for the group that attends it to keep it out of the count.
- Arriving and leaving for the day don't count.

**Latest Lunch Start** and **Latest End of Academic Day** (under Latest times in the schedule) look at the whole schedule, every day and every lane, not one student's path. Latest Lunch Start is the start of the latest lunch block (a block whose type or name is Lunch). Latest End of Academic Day is the latest end of a class block, with a flex block counted as part of the class block before it: a flex right after a class block moves the end to the flex's end. Blocks that aren't class time, like co-curricular, don't count. Each shows the days that have it, and differences are in minutes against the first model.

**Student paths.** Every figure in Compare and the ledger follows a student through the whole two weeks, with two rules:

- **Lunch every day.** A student has lunch every day that has a lunch block (a block whose type or name is Lunch).
- **Same blocks every time.** A student who is in a block one day is in it every day it meets, and one who isn't, isn't. A student with Lunch 1 on Monday has Lunch 1 on every day it meets, and so is in the classes paired with Lunch 1.

Totals show the lowest to highest over the students who can follow both rules. A split whose lanes hold the same blocks in a different order needs no choice, so its lanes stay open as before. If the rules can't all be met, or there are too many ways to follow them, the old rule applies: any lane on any day.

For the worst-case measures, each student is one of the grade groups and follows those rules, and the worst any of them has is shown:

- **Longest Gap:** the most calendar days between two meetings of the same class. The two weeks repeat, so Week 2 runs on into Week 1, and a class that meets once is 14 days from itself. For a block students attend only some meetings of, the meetings are skipped in whatever way the limit allows that leaves the longest gap.
- **Longest Run:** the longest stretch of consecutive class blocks, from the first one's start to the last one's end.
- **Most in sequence:** the most consecutive class blocks.
- **Heaviest day:** the most different classes on one day.

Class blocks are consecutive when they're on the same day, no block of another kind that the student attends comes between them, and the passing between them is 10 minutes or less.

A **flex block** is a class-time block with "Flex" in its name. It doesn't count as a class of its own; it joins a class block it is consecutive with:

1. A flex named for a block next to it ("A Flex" or "Flex A" for Block A) joins that block.
2. Otherwise, a flex next to only one class block joins it.
3. Otherwise, a flex between two class blocks joins the earlier one, unless the earlier one already has a flex and the later one doesn't. Then it joins the later one.

A flex next to no class block is ignored. A joined flex adds to a run's minutes, but not to its count of classes or to the day's classes.

## Blocks students attend only some of

Some blocks repeat through the week, but each student is assigned to only some of the meetings. HD in the Morning Flex proposal has 16 placements, 8 of them on each student's schedule, but a student attends one a week. In a block's settings, set **Each student attends** to **Only some**, then a number **per week** or **per two weeks**. The block then shows a label such as "1/wk" or "1/2wk".

- **What counts:** totals count that many meetings for each student, or all of them where a student has fewer. The counted minutes go to the block, its type and class time. The other meetings go on the **Free time** line.
- **Per week:** each week counts up to the number.
- **Per two weeks:** the two weeks together count up to the number, so each week shows a range (the meetings could fall in either week).
- **Day headers:** they show a range. The low end assumes the student skips that day's meeting and the high end that they attend it. When the number covers every meeting a student has, every meeting counts.
- **Transitions and the longest run:** these still count every meeting, since any of them could be the one a student attends.
- **Meeting length:** if the meetings have different lengths, each counts as the block's average length.
- **With student groups:** the limit applies within each group's own day.

## Exports, downloads and the PDF

- **Export** gives one model or all models as JSON (to share or re-import with **Import**), the bell schedule and totals as CSV, and totals by student group as CSV. **Copy** works everywhere.
- **Import limits:** a file can be up to 5 MB and a model up to 1,000 placed blocks (a busy real schedule has about 120), so that an oversized file can't freeze the page.
- **Download:** on your own computer the browser saves the file at once. In the published version (a claude.ai page) Claude first asks the person to confirm the file name and size; saying no saves nothing.
- **Copy table** (in Compare) copies the comparison to paste into Excel, Google Sheets, Word or Google Docs, with the footnotes under it. Each figure has a cell to itself, and differences are rows of their own, so the numbers can be sorted, charted and added up.
- **PDF** (top bar) saves the view that is open. In Compare it saves the table as shown (the ticked models, in minutes or h:mm) on the smallest of US Letter, Legal and Tabloid that it fits without shrinking the text, or on a page made to its size when it fits none of them. Each label's ⓘ explanation is a numbered footnote, under the table when there is room and on a second page when there isn't. In Schedule it saves the current model's Week 1 and Week 2 as a two-page US Letter landscape PDF, laid out like the Schedule tab and showing the whole schedule. It shows each week's class time, passing and Free time, each day's class time and hours, and every block with its times, colors, split lanes and group or "1/wk" labels. The PDF maker (jsPDF 4.2.1) loads from jsDelivr, or cdnjs if that fails, the first time, so it needs an internet connection. The page only runs a copy that matches its integrity hash; to change the version, update `JSPDF_URLS` and `JSPDF_HASH` together. Characters outside its font, such as emoji, print as "?".
- **Print** appears only on your own computer: a published claude.ai page can't open the print dialog. Use **PDF** there instead.

## Published version

The modeler is published as a claude.ai page: <https://claude.ai/artifact/VbB7uEsZZxXeVuoUnfYb13>. It's private until it is shared from the page's Share menu.

- **Saving:** each person's schedules are saved in their own browser, as with `index.html`. Nobody sees anyone else's, and a private window or cleared site data starts over, so keep downloaded JSON files as backups. To share a model, download its JSON from Export and send it; the other person uses Import.
- **Starting models:** someone opening it for the first time starts with five models, in this order: H'kiss Status Quo, 40/80/80, 45/80/80, 45/70/70 and 45/45/90. `index.html` on this computer starts with the same five, from `starter-models.js`. The other Hotchkiss proposals and peer schools are still in the repo to Import. The two built-in samples appear only if `starter-models.js` is missing or can't be read.
- **Updates for returning visitors:** each time the page loads, it brings the starting models saved in that browser up to date. One the person never changed is replaced by the current version, or removed if it's no longer a starting model. One they changed is kept, and so is anything they made or imported. A new starting model is added; one they deleted stays deleted.
- **Out-of-date note:** at most once a day, the page checks whether any starting model there is an older version. After the update above, that can only be one the person changed. If so, a note at the top says it's out of date and that **Start over** gets the latest. Start over replaces every model in that browser, after offering to download them first. Renaming a changed model makes it the person's own: the note goes away, and the current version is added beside it when the page next loads.
- **Keys:** each entry in `STARTERS` in `build_artifact.py` has a key. Keep the key when you publish a new version of a schedule, even from another file or under another name, so that people's unchanged copies are replaced.
- **Downloads:** only the page's owner (and people in the same Claude organization) can save files from the published page. Claude doesn't let anyone who has just the public link save one, whatever browser they use and even if they are signed in, so the PDF button and Export's Download button are hidden for them. **Copy** in Export and **Copy table** in Compare work for everyone. See [Offer a file download](https://code.claude.com/docs/en/artifacts#offer-a-file-download). Print is not available on the published page.

### Updating it

1. Make the change in `index.html`. To change the starting models, edit their files, or the `STARTERS` list at the top of `build_artifact.py` (each entry is a file and the name of the model in it, in the order they appear).
2. Run `python build_artifact.py`. It rewrites `starter-models.js` from `STARTERS` (commit it with the change), and writes `dist/bell-schedule-modeler.html` (the page to publish, with the starting models written into it and without the outer page tags claude.ai adds itself) and `dist/preview.html` (the same page with those tags, to try on this computer). `dist/` is not kept in git.
3. Republish `dist/bell-schedule-modeler.html` to the same link, keeping the `downloads` capability. Asking Claude Code to "republish the bell schedule modeler to its artifact" does this.

## Not in the repo

`ScheduleDocs/` (the source PDFs and screenshots the peer-school models were built from) is kept locally and listed in `.gitignore`.
