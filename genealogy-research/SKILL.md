---
name: genealogy-research
description: Researching ancestors and building a documented family tree from parish (metric) books, census and revision lists, and archives: interview the user, bring an existing tree to one data format, plan sources for each place and period (parish books, censuses, cadastres, military, migration and repression records), keep the work in Google Sheets on Drive, add only proven facts. Use when the user asks about ancestors, a family tree, GEDCOM, parish/metric books or archive records.
---

# Ancestor research

Use this skill when the user wants to find ancestors, build or extend a family tree, read parish/metric books, or check family facts against archives.

Core rule for the whole process: **never invent, adjust or link facts yourself.** Every fact and every relationship is either backed by a cited record or marked as oral account / hypothesis. When in doubt, ask the user.

Language: this skill is not tied to any language. Talk to the user and write working sheets, questions, reports, tree notes and status tags in the user's language (or the language their existing tree already uses). The tags and labels below are given in English: translate each one once at the start, save the wording in the Settings tab of the tree's research sheet (see Recording) and use exactly that wording for the whole project.

Rules version: **1.7** (since 1.5 only research steps and the rule on exact links changed: a tree or sheet normalized to 1.4 or later needs only a check of its citations and links, see Citations). The Settings tab records which rules version the tree was last brought to (see Stage 1b).

## Stage 0. Resume or start
Before anything else, find out whether earlier work exists:
- Look for a "Genealogy Research" folder on the user's Drive (or in the working folder) yourself if you have access, and ask the user whether there is earlier work: research sheets, notes, a tree, and where (Drive, files, online tree).
- If the folder exists, open the tree's research sheet, read its Settings tab first, then Index, Questions and Searches, and continue from where the work stopped. Don't redo what Searches marks as done.
- If earlier work exists in another form (other sheets, docs, md files), offer to move it into the structure in Recording before going on.
- If a tree exists, go to Stage 1b before any new research: the tree has to follow the current Data format first.
- If nothing exists, go to Stage 1.

## Stage 1. Initialization

### 1a. No tree yet
Interview the user, one short block of questions at a time. Suggest talking to the oldest relatives first: they hold the most and the least time.
- The closest relatives they know: parents, grandparents, great-grandparents, their siblings.
- Surnames on every line, including maiden names.
- Dates (even approximate) of birth, marriage, death.
- Places where these people lived or might have lived: village/town, district, region, country.
- Religion/confession if known (it decides which parish books to search).
- Where each fact comes from: a document they hold, or what relatives said. For what relatives said, ask who exactly told it (see Oral accounts).
- Documents kept at home by them or their relatives: certificates of birth, marriage and death, passports (including old internal passports), military cards, work record books, diplomas, archive certificates, letters, photos with writing on the back, gravestones. Ask for photos or scans. Each one is a source: cite it like any record, naming who keeps it.

### 1b. A tree already exists
Read the tree (file, GEDCOM, online tree, or the user's description), then bring it to one format before researching further.

**Check whether this is already done.** Read the Settings tab. If it records that the tree was normalized to the current rules version, skip the full audit: check only profiles added or changed since that date. If there is no record or it names an older version, run the audit. A new version that changes only research steps, not Data format, Status tags or What goes into the tree, needs no audit: just record the new version.

**Audit (read only).** Prefer a GEDCOM export; otherwise read the online tree. Compare every profile with the Data format and Status tags rules and write a report by category, with counts and a few examples each:
- old or other wordings of tags, and tags in name fields;
- a [DOCUMENT]-style tag on proven facts (now: no tag);
- facts with no tag and no source (ask the user how each is known);
- names not in the agreed form (patronymics, married surnames in the surname field, "?" or "unknown" as a name);
- dates not in the agreed form, Julian dates without [O.S.];
- places not in the agreed form (see Places), modern names in brackets, "to verify" notes, the same place written in different ways;
- citations not in the agreed format, citations pointing to working files, and links that open a whole book instead of the page;
- facts in the tree without a source, though the sheet has the record;
- people born over 110 years ago not marked deceased (see What goes into the tree);
- possible duplicates (flag only, never merge).

**Back up first.** Before the first change, and before any later batch of changes, ask the user to make a full GEDCOM export of the tree and keep it with the date in its name in the tree's Backups folder. On MyHeritage the user requests the export in the tree's settings and the download link comes to the account's email. Don't start changing until the user confirms the backup exists.

**Ask, then change.** Show the report and get the user's yes for each category separately. Then change in small batches, re-read each profile after saving, and write every change as "before → after" with the profile in the Change Log tab, so any change can be undone.

**Form only, not content.** Normalization changes how facts are written, never what they say. A conflict in dates, people or relationships found during the audit goes to the branch tab or the Questions tab, not into a silent fix.

**Online trees:** change profiles in place. Don't re-import a GEDCOM to apply changes: an import usually creates a new tree instead of updating the existing one.

**When done,** record in the Settings tab: the rules version, the date, which part of the tree was covered, and what was left open.

Then:
- List people with missing basic facts (birth, marriage, death dates and places, parents, spouse) and ask the user about them.
- For each existing fact without a source ask how reliable it is: from a document, or from relatives (and from whom). Mark it accordingly.
- Ask about documents kept at home, as in 1a.
- Don't ask what the tree already clearly states.

### 1c. Set up the workspace
- Keep the work on Google Drive if a Drive or Sheets connector is available; otherwise in CSV files in the working folder (see Recording, Where the work is kept). Tell the user which and why.
- Create the "Genealogy Research" folder and the shared "Sources and Places" sheet if they don't exist, then the tree's folder, its "<Tree> Research" sheet with the tabs Index, Questions, Searches, Settings and Change Log, the "<Tree> Proofs" doc, and the Scans and Backups folders. Name the tree's folder after the tree as the user calls it, in English (e.g. "My Tree").
- Fill Settings: the user's language and the exact wording of each tag, the date format, the language of place names, which name goes in the place field on MyHeritage (historical by default, see Places), the archive abbreviations, the links, the rules version and the normalization record (Stage 1b).
- Add a branch tab once branches are agreed in Stage 2.
- Online trees (MyHeritage, etc.) and Google Drive need a matching connector, browser access or the user's own login. If you have none, ask the user to export or share the data.

## Stage 2. Plan branches
- A **branch** starts with the earliest known person bearing a surname and follows that surname line. A wife's maiden surname opens its own branch.
- Research one branch at a time. If the environment supports parallel agents/threads, one branch per agent is a good split.
- While reading a book for one branch, note other surnames of the tree that appear there, because different branches may have lived in the same village. But search a place only for surnames the user's tree links to that place.
- If the place of origin of a surname is unknown, check where the surname clusters (e.g. Ridni for Ukraine) to narrow the search. Treat this as a hint, not evidence.
- Agree the order of branches with the user.

### Plan each research question
Before searching for a person, add the question to the Questions tab (type Research), with:
- The question, specific and answerable (e.g. "Who were Ivan Koval's parents?").
- What is already known, with sources.
- Which sources could answer it, in priority order: the potential sources of the person's region and period that fit this question (see Stage 3), referenced by their IDs.
- What will count as proof.
Update the plan as findings come in. A routine plan doesn't need the user's approval; just follow it and report. Ask first only for steps that cost money, a written request to an archive, or anything that needs the user's own login.

## Stage 3. Research a place

### Learn the place's history first
Before searching a village or town, find out:
- Which states and administrative units it belonged to over time (e.g. Austria-Hungary/Galicia, Poland, Russian Empire, USSR), with years.
- Former names and spellings in each language.
- Which parishes served it, for each confession (Greek Catholic, Roman Catholic, Orthodox, Lutheran, Jewish, etc.), and where their books are kept now. Different confessions in the same village are recorded in different books, often in different parishes.
- Events that touched the place and its people: wars and front lines, border changes, deportations and repressions, famines, resettlements and population exchanges, waves of emigration.

This decides which archives, catalogues and languages to use for each period.

Add each period of the place to the Places tab of the Sources and Places sheet as you learn it (see Data format, Places).

### Potential sources for each region and period
Parish books are only one source. For every region and period where people of the tree lived, list the sources that exist there, what each could give and why it fits that period. Keep them in the shared Sources and Places sheet: the region and period in the Regions tab, its sources in Potential Sources (columns in Recording). The Archive Catalogue tab holds the books and collections actually found; each tree's Searches tab holds what was read for it.

**One list per region and period, not per branch or village.** A region-and-period entry covers one jurisdiction for the span of years it was under one state and administration, e.g. "Galicia, Austria (Austria-Hungary), 1772-1918" or "Lwów voivodeship, Poland, 1919-1939". Use the largest unit whose sources are kept the same way (usually a province, county or district), so every village and every branch from there shares one list; each village's row in Places points to its region. A tree's sheet only points to sources by their IDs and says what was checked for each person (Index, Sources checked).

**Build it** from the place's history, the FamilySearch Wiki for that place and period, the archives' own guides and `source-types.md` in this skill's folder (source types by era, jurisdiction and life event). For each source write: what it could give, why it fits this period and the tree's people, for whom (everyone, heads of households, landholders, men of service age, one confession), the years, where it is kept and how it can be reached (online, free account, the user's login, a written request, a visit), and a priority. Check on the web that it actually covers this place and survived for these years.

**Only what could answer something.** Add a source only if it could give a fact about people of the tree in this region and period. Don't list a whole archive or every collection of a state: Austrian archives matter for a Galician man of service age in 1914, not for everything they hold. Sources looked at and ruled out stay in the list with priority "not applicable" and the reason, so they aren't proposed again.

**Make or extend a list when:**
- a person of the tree is placed in a region and period that has no row in Regions yet;
- a place changes state or administrative unit (e.g. 1772, 1918, 1939, 1941, 1944-1945): each period gets its own entry;
- a person lived through a war at service age or in a front zone: add military records, casualty lists and books of memory for that war;
- a person was deported, repressed, sent to forced labour, resettled or exchanged: add those records, kept where the state that did it kept them;
- a person emigrated or moved: the destination gets its own entry, and the departure entry gets passports and passenger lists;
- a person of another confession appears: add that confession's books, which are usually kept separately.

**Use it.** Before searching for a person, pick the potential sources that fit them (by dates, sex, age, confession, status and events of their life) and list their IDs in the question's Sources to check. Search them in priority order. The search is reasonably exhaustive (see Proven) when every fitting item was checked or is recorded as not online or not accessible. When a source proves empty, missing or newly found, update its row and date.

### Sources
Always use:
- **FamilySearch** (records and catalogue, including unindexed image films) and the **FamilySearch Wiki** to see which sources exist for a place and period.
- **Geneteka** (indexes for Polish lands and former Polish territories).
- **Internet Archive and Google Books** for directories, address calendars, diocesan schematisms, lists of voters and landowners, local histories.

Use when relevant:
- **Arolsen Archives** for WWII forced labourers, camp prisoners and displaced persons.
- **Emigration and passenger lists** (Hamburg lists, Ellis Island, and others) when anyone may have emigrated.
- **Find a Grave, BillionGraves** for burials.
- **Other people's trees** (Geni, WikiTree, MyHeritage, Ancestry): clues only. Nothing from them goes into the tree until a record confirms it.

Then add sources by country and period. Starting points, not a complete list (record types beyond parish books are in `source-types.md`):
- **Ukraine:**
  - Inspector Duck (Ukrainian name "Качиний інспектор", inspector.duckarchive.com): search records and archive descriptions by place and other data; locate archive, fond, opys, sprava and see which years are online.
  - Ridni (ridni.org): where a surname is spread across Ukraine today. A hint for where to look, not a record.
  - Regional state archive sites; Wikimedia Commons scans; the Ukrainian "Pam'iat narodu" database for WWII dead.
- **Poland / former Polish lands:** Geneteka, metryki.genealodzy.pl, szukajwarchiwach.gov.pl, AGAD (eastern Galicia books).
- **Austria-Hungary, Galicia, Bukovina:** Matricula (coverage of Galicia and Bukovina is partial, check first), AGAD, Gesher Galicia, Austrian military records.
- **Russian Empire / USSR:** regional archives, revision lists (revizki), confession lists, "Pamyat naroda" (pamyat-naroda.ru) and OBD Memorial for Red Army soldiers in WWII. These are Russian state sites; they may be blocked in some countries.
- **Belarus:** NIAB and regional archives. **Lithuania:** epaveldas. **Germany:** Archion, Matricula. **Czechia, Slovakia, Hungary:** regional archive portals and FamilySearch.
- **Jewish families:** JewishGen, JRI-Poland, Gesher Galicia.

Search the web for the right regional archive if the place isn't covered above.

### Access
Recent civil records (births, marriages, deaths) sit with the civil registry office, not the archive, and are usually issued only to the person, close relatives or their representatives, with proof of kinship. After a period set by each country's law they move to the state archive and become open for research. Check the period before searching, and for recent records prepare a request from a relative. Periods for the main countries of this skill, from the end of the year of the record:
- **Ukraine:** 75 years with the civil registry office (ДРАЦС), then the regional state archive. Records in the state register can also be requested through any ДРАЦС office or Diia, with proof of kinship.
- **Poland:** births 100 years, marriages and deaths 80 years with the USC, then the state archive (Prawo o aktach stanu cywilnego, art. 28).
- **Russia:** 100 years with ZAGS, then the state archive (Federal law 143-FZ, art. 77).
- **Germany:** births 110 years, marriages 80, deaths 30 with the Standesamt, then the archives (PStG § 5).
- **Czechia:** after births 100 years, marriages 75, deaths 30 anyone may search the books without proving kinship.
- Other countries: check the civil registry law or the national archive's site before searching.

If a source needs an account, a subscription or a visit, look for legal routes: a free copy of the same scans on an official site or FamilySearch, the user's own login, a FamilySearch affiliate library, or a written request to the archive (offer to draft it). Don't get around paywalls, log-ins or site terms. Tell the user what needs their own access.

### Fill the Archive Catalogue
Before reading, list every book/collection for the place in the Archive Catalogue tab: archive, fond-opys-sprava, years, confession, what is online and what is missing (see Recording). Another tree may already have listed them there.

## Stage 4. Searching

### Name variants
For every person search all plausible forms:
- Cyrillic and Latin script, and transliteration variants (Koval, Kowal, Kowall).
- Latin, Polish, German, Russian church forms of given names (Mykhailo = Michael, Michał, Michaelus, Mikhail).
- Folk/everyday forms mapped to every church name they could come from (Oleksa = Oleksii/Alexius or Oleksandr/Alexander; Yevtukh = Yevtykhii).
- Likely clerk errors and sound-alikes in surnames (D/T, H/G/Kh, dropped or doubled letters).
- Surname changes: maiden names, nicknames used as surnames, polonized, russified or germanized forms, changes after emigration. Record each change with its evidence.

### Collect every kind of fact
For each person look for: birth/baptism, marriage, death/burial (gives age, cause, residence, spouse, parents), census and revision lists, confession lists, migration and emigration, military service, school and education, land and property records, court records. The Potential Sources tab says which of these exist for the person's region and period and where.

In each record read everyone, not just the main names: parents, godparents, witnesses, sureties, house number. Relatives often appear there.

Take every fact a record gives, not only the event it is about. A baptism entry, for example, can give the parents' occupation and social status, religion, house number and hamlet, the parents' own origin, the midwife and the godparents; a death entry gives age, cause of death, residence and survivors. Record each in the record's row (Note) with the citation, and add each to the tree for the people of the tree (as an occupation, residence, religion or note).

When a direct line breaks off, research the FAN circle: family (siblings, in-laws), associates (godparents, witnesses, sureties) and neighbours (same house number, hamlet or street). Their records often name the missing person, their parents or where they came from.

### Read scans cheaply
Read in this order and stop at the first step that answers the question.

1. **Check what is done.** Searches, then the Archive Catalogue. Never reopen a book listed as read for the same surnames.
2. **Indexes and descriptions, no scans.** Geneteka and other indexes, Inspector Duck, archive descriptions, tables of contents. An index entry says which page to open; it is not proof.
3. **Existing machine text, if any.** Many scanned PDFs have none, so first check for a text layer (or, on Drive, search for a word that must be in the file). If there is text, search it for each surname by a short stem and its variants in every script the book uses; on Drive use `fullText contains '...'`. To find the page, search the text with a script, without reading it whole. A hit says where to look. No hit proves nothing.
4. **Find the page.** Put four pages in one 2x2 picture, about 760 px wide each, and step through the book (e.g. every 20th page, then closer) to find the village, year and section. A village is often named only on the first page of its section, so look for headings. Never read names or ages from these.
5. **Read the whole page** at about 1000 px on the long side, one two-page spread per picture. This finds the household or entry.
6. **Zoom in on the entry** (only its rows, with the name, age and remark columns) before writing anything down. Every name, patronymic, surname, age and date that goes into the sheet is read from the zoomed picture. If it is still in doubt, zoom in once more on that word, then mark it (?).

Don't:
- open a whole page at 2000 px: it costs about four times as much as step 5 and read no better in a small test;
- read names or ages from a small picture of the page: at 600 px per spread over a third came out wrong or unreadable, and a wrong age can come without any sign of doubt;
- open a Commons "File:" page or a viewer page when the picture itself has an address.

**Where the pictures come from.**
- **By default, the tree's Scans folder on the user's Drive, read on their computer.** With Google Drive for desktop, the Drive is an ordinary folder there (e.g. `G:\My Drive\Genealogy Research\My Tree\Scans`), and a session running on that computer opens the PDFs straight from it. First look whether the book is already there. If not, download it once, straight into Scans, one book at a time; name the file with the archive reference, place and years, and wait until it has synced. Keep the books: they are the user's own archive, so never delete them from Scans.
- **How to read the file.** Cut pages, page parts and 2x2 sheets from the PDF with a short script (e.g. Python with PyMuPDF) into a temporary local folder and open only those pictures. In a test on one page this took about 4,500 tokens against about 15,100 through a browser. A book read from Drive takes about its own size in Drive's cache on the computer, so check free disk space before large books.
- **No Drive on the computer:** download the book to a local working folder, then move it to Scans, or keep it there if there is no Drive.
- **Otherwise the browser**, for books that can't be downloaded. Open the direct picture address (on Commons, the page's 3840px thumbnail), with one screenshot of the page and one of the region needed. Write addresses in plain letters, not %-codes.
- A Drive connector alone may not make a book readable: it may refuse large files (over 10 MB in our case). Use the computer.
- The scan in Scans is a working copy. Cite the archive and the public online page, never the Drive file (see Working files are not sources).

**Sessions.** Every step rereads the whole conversation, so a long session costs more than the scans. Start a new session or helper for each archive file (book), not for each page. Give it the place, the years, the surnames with variants, the sheet's columns and this section. Open several pictures in one step. It writes its rows to a file as it goes and returns only a short summary: found, in doubt, what was read, what is left.

**Helpers read blind.** Give the surnames to look for, never the expected answer (age, father's name, date). Ask for the text as written, (?) for doubt and [illegible] instead of a guess. When a reading differs from the sheet, zoom in again before changing anything.

### Read carefully
- If a scan is hard to read, give the reading with its uncertainty ("Paraska or Praskovia?") rather than a guess presented as fact. If the environment allows, save a screenshot of that part of the record in the tree's Scans folder and link it in the row's Note.
- Readings that decide identity, a relationship, a name or a date: show the user the screenshot next to your reading, so they can check it. Machine reading of old handwriting makes mistakes.
- For dates before calendar reform, note whether the date is Julian or Gregorian (see Data format, Dates).
- Note each source's limits: missing years, torn pages, books without the mother's maiden name. Report "not online" or "page missing" instead of "not found".

### Weigh the evidence
For each record used as evidence, note in its row's Evidence column:
- **Source:** original (scan of the parish book), derivative (index, transcription, later copy, another person's tree) or authored (published genealogy).
- **Information:** primary (recorded at the time by someone who knew, e.g. the baptism entry for a birth date), secondary (recorded later or from hearsay, e.g. birth date in a later passport) or undetermined (the record doesn't show who gave it, e.g. age at death in a burial entry, or a fact in a tree without sources). An original record can carry secondary or undetermined information.
- **Evidence:** direct (states the fact), indirect (implies it only together with other records) or negative (an expected entry is missing from a book that is complete for that period).
Weigh by quality, not count: one original record with primary information outweighs several derivatives that repeat each other.

## Recording

### Where the work is kept
All working data goes in spreadsheets with fixed tabs and columns, so every session and every tree reads it the same way. Names of folders, files and system tabs are in English; branch tabs are named by surname in the tree's language; cell contents are in the user's language.

**Google Drive (default when a Drive or Sheets connector is available):**

```
Genealogy Research/                 folder
  Sources and Places                spreadsheet, shared by all trees
  <Tree>/                           folder per tree, e.g. "My Tree"
    <Tree> Research                 spreadsheet: everything about this tree
    <Tree> Proofs                   doc: research plans' long text, proof arguments, transcriptions
    Scans/                          downloaded books (PDF) and screenshots of record parts
    Backups/                        dated GEDCOM exports
```

One tree is one research. **Sources and Places** holds what exists in archives and online for each region and period, so another tree from the same region reuses it. **<Tree> Research** holds what was found and searched for this tree.

**Without Drive:** keep the same structure as folders in the working folder, with one CSV file per tab (e.g. `Genealogy Research/My Tree/My Tree Research/Index.csv`, header row = the columns below) and the Proofs doc as `My Tree Proofs.md`. Tell the user that local files in a chat session may not survive it, and ask them to download the folder after each session or connect Drive.

**Rules for both:**
- Column headers exactly as named below, in English, so any session finds them; cell contents in the user's language.
- Find a tab's rows before adding: add or update, never duplicate. Keep the column order; add a column only at the end and note it in Settings.
- Use the user's existing files. If they already keep research in other files or tabs, offer to move them into this structure (map each old file or tab to its new place, show the plan, move only after the user's yes, and keep the old files until the user has checked the new ones).
- Links between tabs go through IDs, not row numbers. Spreadsheet links to a tab use its tab ID (gid), kept in Settings.

### <Tree> Research (spreadsheet)

**Index:** one row per person found in any source, linked to the tree or not.

| Column | Content |
|---|---|
| ID | Branch prefix and number, e.g. KOV-007. Never reused or renumbered. |
| Name | Standard form, as in Data format, Names. |
| Name variants | Forms seen in records (Kowal, Kowall, Joannes). |
| Years | Birth/death or "about 1872", as the sources give them. |
| Tab | Branch tab where the person's records are. |
| Status | Confidence of the person's link to the tree (levels below), or "not linked" for a bearer with no known link. |
| Records | Number of rows in the branch tab. |
| Tree profile | ID or link of the profile in the online tree, if added. |
| Sources checked | Potential sources searched for this person, with result: "AH-GAL-1772-1918/S1 found; S2 not online; S6 nothing found". |

**One tab per branch** (named by the branch surname; "Others" for people of the tree outside any branch): one row per record about a person, sorted by person ID, then by date. A record naming several people of the tree gets a row for each of them.

| Column | Content |
|---|---|
| ID | Person ID from Index. |
| Name | Name as in Index; the form written in the record goes in Note. |
| Record type | Birth/baptism, marriage, death/burial, census, confession list, cadastre, military, oral account, online tree profile, ... |
| Date | Date of the event, as Data format, Dates says. |
| Village/parish | Place string from the Places tab, with house number if given. |
| Role | Role of this person in the record: child, father, mother, bride, godparent, witness, deceased, head of household, ... |
| Archive and reference | Full citation with the frame or page and the record number, as Data format, Citations says. |
| Link | Direct URL to the exact frame or page, never only to the book (see Data format, Citations). |
| Evidence | Source, information, evidence: e.g. "original, primary, direct" (see Weigh the evidence). |
| Status | Confidence level of the facts from this record, in the words from Settings. |
| In tree | Added (date), to add, or not for the tree (and why). |
| Note | Every other fact from the record (occupation, status, godparents, cause of death, age), the forms as written, readings in doubt. |
| Proof | Heading in the Proofs doc, if a transcription or proof argument is there. |
| Linked to | IDs of related people in the record, one per cell from this column on. |

**Searches:** what was read or searched for this tree, so it isn't repeated. One row per book read for a set of surnames, or per database query.

| Column | Content |
|---|---|
| Date | When searched. |
| Kind | Book or database. |
| Source | Archive and reference (as in Archive Catalogue) or the database name. |
| Potential source | Region ID and source ID, if it comes from Potential Sources. |
| Searched for | Surnames and names with every variant tried. |
| Scope | Part read (years, record types, frames) or the query's filters (place, years, record type). |
| Result | Found (person IDs) or nothing found. |
| Left to read | Years, sections or surnames not yet covered. |

**Questions:** research questions and questions for relatives.

| Column | Content |
|---|---|
| ID | Q1, Q2, ... |
| Type | Research, for relatives, or conflict. |
| People | Person IDs. |
| Question | Specific and answerable. |
| Known so far | With row references or citations. |
| Sources to check | Potential source IDs, in priority order. |
| Proof will be | What will count as an answer. |
| Status | Open, answered, closed (why). |
| Answer | Result and its confidence level, with the date. |

**Settings:** two columns, Key and Value. Holds: the user's language; the exact wording of each status tag and label; the date format for the sheets (default DD.MM.YYYY); the language of place names; the place field choice for MyHeritage (historical by default, see Places); archive abbreviations used in citations; links to the online tree and the Sources and Places sheet; the rules version and the normalization record (Stage 1b); added columns; tab IDs (gid) of every tab.

**Change Log:** every change made to the online tree or to existing rows, so it can be undone.

| Column | Content |
|---|---|
| Date | When changed. |
| Where | Online tree or sheet and tab. |
| Person | Person ID and profile. |
| Field | Fact or field changed. |
| Before | Value before. |
| After | Value after. |
| Why | Reason, or the audit category. |
| Backup | Name of the GEDCOM backup made before this batch. |

### <Tree> Proofs (doc)
Text too long for a cell, under one heading per question or person ID ("Q4. Parents of KOV-007"):
- Research plans with their reasoning, when longer than the Questions row.
- Proof arguments for identifications and relationships (see below).
- Word-for-word transcriptions and translations of key records, with the screenshot from Scans.
The branch tab's Proof column points to the heading.

### Sources and Places (spreadsheet, shared by all trees)

**Regions:** one row per region and period (see Stage 3).

| Column | Content |
|---|---|
| Region ID | State and region codes plus years, e.g. AH-GAL-1772-1918. |
| Region and period | e.g. "Galicia, Austria (Austria-Hungary), 1772-1918". |
| Administration | Units of that time, with years of changes. |
| Confessions | Confessions with their own books there. |
| Record languages | Languages the records are written in. |
| Events | Wars and fronts, border changes, deportations, resettlements, emigration. |
| Trees here | Trees and branches with people in this region and period. |
| Updated | Date and what changed. |

**Places:** one row per place and period.

| Column | Content |
|---|---|
| Place | Modern name, to group the rows of one place. |
| From, To | Years this row applies. |
| Exact string | The place as written in the tree and the sheets for this period (see Data format, Places). |
| Region ID | Its row in Regions. |
| Spellings | Names in other languages and record forms. |
| Modern name | In MyHeritage's form if the tree is there. |

**Potential Sources:** what could exist for each region and period, and why it fits (see Stage 3).

| Column | Content |
|---|---|
| Region ID | Row in Regions. |
| Source ID | S1, S2, ... within the region. Never renumbered; a dropped one is marked dropped with the reason. |
| Source | Kind of record and its scope, e.g. "Greek Catholic parish books, parish of X". |
| Years | Years it covers. |
| Gives | Facts it can give. |
| Why it fits | Why it matters for people of this region and period. |
| For whom | Everyone, heads of households, landholders, men of service age, one confession, ... |
| Where and access | Archive or site, and how: online free, free account, user's login, written request, visit. |
| Availability | Online, not online, not surviving, unknown. |
| Priority | High, medium, low, or not applicable (reason in Why it fits). |
| Catalogue | Archive and reference of its books in Archive Catalogue. |
| Updated | Date. |

**Archive Catalogue:** each book or collection found, with what exists, not who was searched (that is in each tree's Searches).

| Column | Content |
|---|---|
| Archive and reference | e.g. fond-opys-sprava; the key other tabs refer to. |
| Place/parish | Places and parish it covers, as in Places. |
| Confession | Confession of the parish or office. |
| Record type | Births, marriages, deaths, census, ... |
| Years | Years it covers. |
| Gaps | Missing years, pages or sections. |
| Online | Where (site, film or item number) and link, or "not online". |
| Region ID, Source ID | Its potential source. |
| Note | Description problems, other copies (duplicates, films). |

**Archives:** Abbreviation, full name, site. Citations use these abbreviations everywhere.

**Given Names:** Form seen (folk, church or foreign form), Standard name, Language, Note. Fills Stage 4, Name variants, and is reused by every tree.

### What to write
- Record ALL bearers of the surname found in any source, even with no known link to the tree yet.
- Every fact carries a full citation (see Data format, Citations). Cite only what you actually saw: if the record was found through an index and you opened the scan, cite both; if you saw only the index, cite only the index (a derivative source), and the fact isn't proven until the scan is checked.
- For every identification (same person, surname change, parent-child) write the reasoning: which records, what matches, what conflicts, and which namesakes were ruled out. For a proven link one or two lines in the Note are enough. For anything rated probable or hypothesis, write a short proof argument in the Proofs doc: the question, evidence for, evidence against and gaps, how each conflict is explained, the conclusion and its level.
- For records an identification or relationship rests on, add to the Proofs doc a word-for-word transcription in the record's language (mark unclear words with [?]) and a translation. Other records need only the extracted facts.
- Give each fact and identification one confidence level. These are the same levels as the status tags in the tree, with the same words:
  - **Proven:** follows the Genealogical Proof Standard: the available sources were searched reasonably exhaustively, every fact is cited and every conflict is resolved. In practice:
    - A fact about a person already identified (a date, residence, occupation): one original record with primary information that no other record contradicts.
    - An identity or relationship (this Ivan is that Ivan, these are his parents): a record links the people directly, and the books searched for that place and period show no other candidate with the same name, or every such candidate was ruled out by dates, house number, spouse, godparents or other records. Write the reasoning (see above). Only a link with a namesake who can't be ruled out drops to probable.
    - A proven conclusion can be reopened if new evidence contradicts it.
    No tag in the tree.
  - **Probable:** strong match but some gap or conflict. Tag [PROBABLE].
  - **Hypothesis:** possible, not shown by records. Tag [HYPOTHESIS].
  - **Eyewitness:** oral account from someone who witnessed it, not confirmed by a record. Tag [EYEWITNESS].
  - **From relatives:** oral account heard from others, not confirmed by a record. Tag [FROM RELATIVES].
  - **Disproven:** records show it is wrong (e.g. a candidate turned out to be another person). In the sheet only, never in the tree. Keep the reasoning, so nobody checks the same lead again.
- Flag discrepancies (age, spouse's name, dates). Never correct them silently.
- Look for the same people across records and tabs; give one person one ID, and list the forms in Name variants.
- Before reading a book or searching a database, check Searches; don't re-read what is done unless the user asks.

Example rows (fictional), branch tab "Koval":

```
ID      | Name        | Record type       | Date                  | Village/parish                                      | Role  | Archive and reference                     | Link  | Evidence                 | Status   | In tree | Note                                                                                       | Proof                       | Linked to
KOV-007 | Ivan Koval  | birth/baptism     | 12.03.1872 [O.S.]     | X, Y district, Galicia, Austria-Hungary, house 15   | child | <archive>, f. NNN, op. N, spr. NNN, rec. N, fr. N | <url> | original, primary, direct | probable | to add  | As written: Joannes. N.S. 24.03.1872. Greek Catholic. Godparents Petro Senyk (or Senko?), Maria Senyk; midwife Kateryna Hnatyshyn. Tree says b. 1873. | Q4. Parents of KOV-007 | KOV-003, SEN-002
KOV-003 | Mykhailo Koval | birth/baptism  | 12.03.1872 [O.S.]     | X, Y district, Galicia, Austria-Hungary, house 15   | father| <same>                                    | <url> | original, primary, direct | proven   | added 21.12.2026 | Farmer.                                                                          |                             | KOV-007, SEN-002
```

In Index, KOV-007 would have Sources checked: "AH-GAL-1772-1918/S1 found; S2 not online; S6 nothing found".

## What goes into the tree
- Facts and relationships rated **proven**, each with its original source (the record itself, not a working sheet). Small confirmed details count too: godparent, witness, surety, residence, occupation, house number, religion, cause of death.
- Probable links and hypotheses go in only with the user's agreement and their tag. Otherwise they stay in the research sheet.
- Disproven links never go in. If one is already in the tree, show the user the reasoning and ask before removing it.
- Oral accounts go in with the user's agreement, as Oral accounts says.
- Data that comes only from the user's own online trees (e.g. their FamilySearch tree) without a record: ask the user where it came from. If from relatives, tag it as Oral accounts says. If the origin is unknown, tag it [HYPOTHESIS] and note "from the tree, no source".
- If a record contradicts relatives' memory (e.g. a different wife's name), keep both versions on one profile until records show they are different people.
- Never merge people just because names match.
- Mark as deceased people born over 110 years ago, with no marriage or child in the last 95 years, so their profiles aren't hidden as living (the same rule FamilySearch uses). Note in the description that no death date is known.
- After each save in an online tree (MyHeritage, etc.), re-read the profile to confirm it saved. Work at a calm pace to avoid rate limits.

### Oral accounts
- For every fact from relatives, ask who exactly said it, how they are related to the person, and whether they saw it themselves or heard it from someone else. Write this in the fact's description, e.g. "Told by: the person's daughter Maria Koval, 2025; she was present."
- Tag it [FROM RELATIVES] (or [EYEWITNESS], see below) until a record confirms it. Once a record confirms it, remove the tag and cite the record; keep the informant line.

- A fact told by someone who witnessed it themselves (e.g. a daughter who was at the funeral) gets the tag [EYEWITNESS] instead, with the informant named. What relatives only heard from others keeps [FROM RELATIVES].

### Status tags
Tags show what is not proven. A fact with no tag is proven and carries its source.
- [PROBABLE]: probable.
- [HYPOTHESIS]: hypothesis.
- [EYEWITNESS]: oral, from someone who witnessed it themselves; not confirmed by a record.
- [FROM RELATIVES]: oral, heard from others; not confirmed by a record.
- [O.S.]: the date is Julian (Old Style), see Dates.

Where tags go:
- On facts: at the start of the fact's description (or of its note, if the description is empty).
- Every fact of a deceased person that has no citation of a record (a gravestone photo counts as a record) gets a tag, in every generation, not only the oldest ones. Check the whole tree for untagged facts, not just the wording of existing tags.
- On a person, at the start of the biography, only in two cases: the person's link to the tree itself is not proven (e.g. parentage is probable), or the person has no facts at all, only a name with no cited source (e.g. "[FROM RELATIVES] Known only by name from relatives; no record found."). Otherwise don't tag a person for the status of their separate facts.
- Never in a name field, because it breaks search and matches.

Write the tags in the user's language, exactly as saved in Settings (see Language). Convert other wordings ("according to relatives", "[ASSUMPTION]", a [DOCUMENT]-style tag on proven facts and the like) to these tags, as part of Stage 1b. For living people only convert existing marks to this format; change nothing else.

## Data format
The same rules for every tree and every working sheet, so the tree reads one way and searches and matches work. The Settings tab holds the project's choices.

### Names
- Given name: the standard modern form in the tree's language (Mykhailo, not Michael, Michał or Michaelus). The forms written in records go in the fact's description, as written.
- Surname: the surname at birth. Women are recorded under their maiden surname; a married surname goes in the married-name or alternate-name field.
- Spelling variants seen in records (Koval, Kowal) go in alternate names, not in the main name.
- No patronymic in the name field or the description: the father is shown by the tree itself. When a record gives a person's patronymic and the father is not in the tree, add the father's profile with that given name, citing the record as the source. Add his surname only if a record supports it.
- Nicknames go in the nickname field. Leave an unknown name empty; don't write "?", "unknown" or "N.N.".

### Dates
- Write only what the source gives: never turn a year into a full date, or an age into a birth date.
- Approximate dates use the tree's own qualifiers (about, before, after, between), not free text, so they still sort and match.
- A year calculated from an age: put "about <year>" in the date field and write in the description how it was calculated, e.g. "Calculated from age 45 at death, 1917."
- Julian dates: the date field keeps the date as written in the record, with the tag [O.S.]; the description gives the Gregorian date, e.g. "N.S.: 24.03.1872".
- In the working sheets use one date format, saved in Settings (default DD.MM.YYYY).

### Places
Which name goes in the place field depends on where the tree is kept.

**Default, for every tree and working sheet:** the place as it was at the date of the record: historical name, then district/county, province and the state of that time. Example: "Zhovkva, Zhovkva county, Galicia, Austria-Hungary". Write the historical name in the language chosen in Settings. Don't put the modern name in brackets in the place field: write it as a separate line in the fact's description, e.g. "Now: Zhovkva, Lviv oblast, Ukraine" (in the user's language).

**MyHeritage, only if the user asks:** MyHeritage's map and place tools work only with modern names. If the user wants the map, put the modern place in the place field, in the standard form MyHeritage suggests, and the historical place as a separate line in the description, e.g. "Then: Zhovkva, Zhovkva county, Galicia, Austria-Hungary". Record the choice in Settings and keep it for the whole tree.

For all trees:
- Check the administrative belonging yourself against the place's history before writing it; never leave notes like "to verify" in the place field.
- The Places tab of the Sources and Places sheet keeps one exact string for each place and period, with the years it applies, its region, the spellings in other languages and the modern name (in MyHeritage's form if the tree is there). Copy the strings from there, so the same village is always written the same way.

### Citations
- From specific to general: the record (type, date, names, record number), the book (archive, reference, years, parish), frame/page, a direct URL to that frame, and the date accessed.
- **The link must open the exact page, not the book.** A link to a whole file, book or viewer without a page is not finished. Use the form that holds the page: on Commons `.../wiki/File:NAME.pdf?page=N`, on FamilySearch the image's own `ark:/61903/3:1:...` address. If a site can't link to a page, link the book and write the image number in the citation, e.g. "image 129 (the site has no page links)".
- **The citation must name the exact record:** the entry, household or line number as written, and the side of the page or its part if there is no number. Open the link and check that the record is there before saving the row.
- **A fact goes into the online tree together with its source:** the citation and the exact link go in the source of that fact itself, not only in the sheet or the person's notes. If the link or the record number is missing, finish it in the sheet first. After saving, re-read the profile and check that the source is there.
- Keep each archive's own reference system, so the file can be ordered: fond-opys-sprava-folio for archives of the former USSR, written with the tree's language abbreviations (in Ukrainian: ф., оп., спр., арк.); the archives' own systems for Polish, Austrian, German and other archives (e.g. zespół and sygnatura in Poland).
- Use the same archive abbreviations throughout; keep the list in the Archives tab of the Sources and Places sheet.

## Working files are not sources
- The Genealogy Research folder (the Sources and Places sheet, each tree's research sheet, Proofs doc and scans) and any other files made during the research are working notes for the research only. They are not sources and are not for publication.
- Never cite or link them as a source in anything published or shared: an online tree, a GEDCOM, a report or article for relatives or others. Cite the original record instead, as Citations says.
- This covers source fields and notes on tree profiles too: no "see research sheet", "per catalogue" or links to working files.

## DNA
- DNA matches are clues, like other people's trees. A relationship counts as proven by DNA only together with records that support it, and only when the shared amount fits the proposed relationship.
- A match's tree is another person's tree: nothing goes into the tree from it until a record confirms it.
- Ask a living relative to test only with their informed consent, and don't share anyone's DNA results or match list without their permission.
- When DNA is used for a conclusion, cite it: the test company, whose test, the match, the shared amount and the date viewed.

## Living people
- Don't research living people beyond the basic facts the tree needs (name, birth year, parents, spouse).
- Keep their data out of anything shared or published unless the user says so.
- Before publishing or sharing, discuss sensitive facts with the user when the person's children or other close relatives may be alive: birth outside marriage, adoption, repression, illness, a criminal record.

## Questions for relatives
- Keep unconfirmed candidates and gaps the archives can't close in the Questions tab (type For relatives), each with the record's row and one specific question.
- Check questions against the tree first: don't ask what it already clearly states.

## Reports
Short: what was found, what is proven, what is only a hypothesis, where you looked and what isn't online, and the proposed next step. Propose the next step rather than waiting.
