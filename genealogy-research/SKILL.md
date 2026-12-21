---
name: genealogy-research
description: Researching ancestors and building a documented family tree from parish (metric) books, census and revision lists, and archives: interview the user, bring an existing tree to one data format, pick sources by place history, keep registers, add only proven facts. Use when the user asks about ancestors, a family tree, GEDCOM, parish/metric books or archive records.
---

# Ancestor research

Use this skill when the user wants to find ancestors, build or extend a family tree, read parish/metric books, or check family facts against archives.

Core rule for the whole process: **never invent, adjust or link facts yourself.** Every fact and every relationship is either backed by a cited record or marked as oral account / hypothesis. When in doubt, ask the user.

Language: this skill is not tied to any language. Talk to the user and write registers, questions, reports, tree notes and status tags in the user's language (or the language their existing tree already uses). The tags and labels below are given in English: translate each one once at the start, save the wording in `conventions.md` and use exactly that wording for the whole project.

Rules version: **1.4**. `conventions.md` records which rules version the tree was last brought to (see Stage 1b).

## Stage 0. Resume or start
Before anything else, find out whether earlier work exists:
- Ask the user whether there are registers, a source catalogue, a questions file, `conventions.md` or a tree from earlier sessions, and where (files, Google Drive, online tree).
- If you have access to likely places (working folder, the user's Drive), look for them yourself.
- If they exist, read `conventions.md` first, then the rest, and continue from where the work stopped. Don't redo what the source catalogue marks as done.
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

**Check whether this is already done.** Read `conventions.md`. If it records that the tree was normalized to the current rules version, skip the full audit: check only profiles added or changed since that date. If the file is missing or records an older version, run the audit.

**Audit (read only).** Prefer a GEDCOM export; otherwise read the online tree. Compare every profile with the Data format and Status tags rules and write a report by category, with counts and a few examples each:
- old or other wordings of tags, and tags in name fields;
- a [DOCUMENT]-style tag on proven facts (now: no tag);
- facts with no tag and no source (ask the user how each is known);
- names not in the agreed form (patronymics, married surnames in the surname field, "?" or "unknown" as a name);
- dates not in the agreed form, Julian dates without [O.S.];
- places not in the agreed form (see Places), modern names in brackets, "to verify" notes, the same place written in different ways;
- citations not in the agreed format, and citations pointing to working files;
- people born over 110 years ago not marked deceased (see What goes into the tree);
- possible duplicates (flag only, never merge).

**Back up first.** Before the first change, and before any later batch of changes, ask the user to make a full GEDCOM export of the tree and keep it with the date in its name. On MyHeritage the user requests the export in the tree's settings and the download link comes to the account's email. Don't start changing until the user confirms the backup exists.

**Ask, then change.** Show the report and get the user's yes for each category separately. Then change in small batches, re-read each profile after saving, and write every change as "before → after" with the profile in `normalization-log.md`, so any change can be undone.

**Form only, not content.** Normalization changes how facts are written, never what they say. A conflict in dates, people or relationships found during the audit goes to the branch register or `questions.md`, not into a silent fix.

**Online trees:** change profiles in place. Don't re-import a GEDCOM to apply changes: an import usually creates a new tree instead of updating the existing one.

**When done,** record in `conventions.md`: the rules version, the date, which part of the tree was covered, and what was left open.

Then:
- List people with missing basic facts (birth, marriage, death dates and places, parents, spouse) and ask the user about them.
- For each existing fact without a source ask how reliable it is: from a document, or from relatives (and from whom). Mark it accordingly.
- Ask about documents kept at home, as in 1a.
- Don't ask what the tree already clearly states.

### 1c. Set up the workspace
- Ask where to keep registers: local files (default) or Google Drive (docs/sheets). Use what the user picks.
- Create `conventions.md`: the user's language and the exact wording of each tag, the date format for registers, the language of place names, which name goes in the place field on MyHeritage (historical by default, see Places), the archive abbreviations used in citations, where the working files are kept, the rules version and the normalization record (Stage 1b).
- Create a source catalogue (`source-catalogue.md`), a shared surname index (`surname-index.md`), a place list (`places.md`, see Places) and a questions file (`questions.md`). Create a register per branch (`<surname>-register.md`) once branches are agreed in Stage 2.
- Online trees (MyHeritage, etc.) and Google Drive need a matching connector, browser access or the user's own login. If you have none, ask the user to export or share the data.

## Stage 2. Plan branches
- A **branch** starts with the earliest known person bearing a surname and follows that surname line. A wife's maiden surname opens its own branch.
- Research one branch at a time. If the environment supports parallel agents/threads, one branch per agent is a good split.
- While reading a book for one branch, note other surnames of the tree that appear there, because different branches may have lived in the same village. But search a place only for surnames the user's tree links to that place.
- If the place of origin of a surname is unknown, check where the surname clusters (e.g. Ridni for Ukraine) to narrow the search. Treat this as a hint, not evidence.
- Agree the order of branches with the user.

### Plan each research question
Before searching for a person, write a short plan in the branch register:
- The question, specific and answerable (e.g. "Who were Ivan Koval's parents?").
- What is already known, with sources.
- Which sources could answer it, in priority order (by place history, see Stage 3).
- What will count as proof.
Update the plan as findings come in. A routine plan doesn't need the user's approval; just follow it and report. Ask first only for steps that cost money, a written request to an archive, or anything that needs the user's own login.

## Stage 3. Research a place

### Learn the place's history first
Before searching a village or town, find out:
- Which states and administrative units it belonged to over time (e.g. Austria-Hungary/Galicia, Poland, Russian Empire, USSR), with years.
- Former names and spellings in each language.
- Which parishes served it, for each confession (Greek Catholic, Roman Catholic, Orthodox, Lutheran, Jewish, etc.), and where their books are kept now. Different confessions in the same village are recorded in different books, often in different parishes.

This decides which archives, catalogues and languages to use for each period.

Add each period of the place to `places.md` as you learn it (see Data format, Places).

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

Then add sources by country and period. Starting points, not a complete list:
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

### Build the source catalogue
Before reading, list every book/collection for the place: archive, fond-opys-sprava, years, confession, what is online and what is missing. Keep this in the source catalogue (see Recording).

## Stage 4. Searching

### Name variants
For every person search all plausible forms:
- Cyrillic and Latin script, and transliteration variants (Koval, Kowal, Kowall).
- Latin, Polish, German, Russian church forms of given names (Mykhailo = Michael, Michał, Michaelus, Mikhail).
- Folk/everyday forms mapped to every church name they could come from (Oleksa = Oleksii/Alexius or Oleksandr/Alexander; Yevtukh = Yevtykhii).
- Likely clerk errors and sound-alikes in surnames (D/T, H/G/Kh, dropped or doubled letters).
- Surname changes: maiden names, nicknames used as surnames, polonized, russified or germanized forms, changes after emigration. Record each change with its evidence.

### Collect every kind of fact
For each person look for: birth/baptism, marriage, death/burial (gives age, cause, residence, spouse, parents), census and revision lists, confession lists, migration and emigration, military service, school and education, land and property records, court records.

In each record read everyone, not just the main names: parents, godparents, witnesses, sureties, house number. Relatives often appear there.

Take every fact a record gives, not only the event it is about. A baptism entry, for example, can give the parents' occupation and social status, religion, house number and hamlet, the parents' own origin, the midwife and the godparents; a death entry gives age, cause of death, residence and survivors. Record each in the register with the citation, and add each to the tree for the people of the tree (as an occupation, residence, religion or note).

When a direct line breaks off, research the FAN circle: family (siblings, in-laws), associates (godparents, witnesses, sureties) and neighbours (same house number, hamlet or street). Their records often name the missing person, their parents or where they came from.

### Read carefully
- If a scan is hard to read, give the reading with its uncertainty ("Paraska or Praskovia?") rather than a guess presented as fact. If the environment allows, save a screenshot of that part of the record and attach it to the register entry.
- Readings that decide identity, a relationship, a name or a date: show the user the screenshot next to your reading, so they can check it. Machine reading of old handwriting makes mistakes.
- For dates before calendar reform, note whether the date is Julian or Gregorian (see Data format, Dates).
- Note each source's limits: missing years, torn pages, books without the mother's maiden name. Report "not online" or "page missing" instead of "not found".

### Weigh the evidence
For each record used as evidence, note in the register:
- **Source:** original (scan of the parish book), derivative (index, transcription, later copy, another person's tree) or authored (published genealogy).
- **Information:** primary (recorded at the time by someone who knew, e.g. the baptism entry for a birth date), secondary (recorded later or from hearsay, e.g. birth date in a later passport) or undetermined (the record doesn't show who gave it, e.g. age at death in a burial entry, or a fact in a tree without sources). An original record can carry secondary or undetermined information.
- **Evidence:** direct (states the fact), indirect (implies it only together with other records) or negative (an expected entry is missing from a book that is complete for that period).
Weigh by quality, not count: one original record with primary information outweighs several derivatives that repeat each other.

## Recording

### Branch register (`<surname>-register.md` or a Drive doc/sheet)
- Record ALL bearers of the surname found in any source, even with no known link to the tree yet.
- Every fact carries a full citation (see Data format, Citations). Cite only what you actually saw: if the record was found through an index and you opened the scan, cite both; if you saw only the index, cite only the index (a derivative source), and the fact isn't proven until the scan is checked.
- For every identification (same person, surname change, parent-child) write the reasoning: which records, what matches, what conflicts, and which namesakes were ruled out. For a proven link one or two lines are enough. For anything rated probable or hypothesis, write it as a short proof argument: the question, evidence for, evidence against and gaps, how each conflict is explained, the conclusion and its level.
- For records an identification or relationship rests on, add a word-for-word transcription in the record's language (mark unclear words with [?]) and a translation. Other records need only the extracted facts.
- Give each fact and identification one confidence level. These are the same levels as the status tags in the tree, with the same words:
  - **Proven:** follows the Genealogical Proof Standard: the available sources were searched reasonably exhaustively, every fact is cited and every conflict is resolved. In practice:
    - A fact about a person already identified (a date, residence, occupation): one original record with primary information that no other record contradicts.
    - An identity or relationship (this Ivan is that Ivan, these are his parents): a record links the people directly, and the books searched for that place and period show no other candidate with the same name, or every such candidate was ruled out by dates, house number, spouse, godparents or other records. Write the reasoning in the register (see above). Only a link with a namesake who can't be ruled out drops to probable.
    - A proven conclusion can be reopened if new evidence contradicts it.
    No tag in the tree.
  - **Probable:** strong match but some gap or conflict. Tag [PROBABLE].
  - **Hypothesis:** possible, not shown by records. Tag [HYPOTHESIS].
  - **Eyewitness:** oral account from someone who witnessed it, not confirmed by a record. Tag [EYEWITNESS].
  - **From relatives:** oral account heard from others, not confirmed by a record. Tag [FROM RELATIVES].
  - **Disproven:** records show it is wrong (e.g. a candidate turned out to be another person). Register only, never in the tree. Keep the reasoning, so nobody checks the same lead again.
- Flag discrepancies (age, spouse's name, dates). Never correct them silently.
- Look for the same people across records and registers; merge or cross-reference them, and keep a shared surname index.

Example entry (fictional):

```
### Ivan Koval, b. 1872
- Birth: 12.03.1872 [O.S.], village X, Y county, Galicia, Austria-Hungary.
  N.S.: 24.03.1872. Now: X, Z oblast, Ukraine.
  Greek Catholic parish of St. Michael.
  Source: <archive>, f. NNN, op. N, spr. NNN, rec. N, fr. N. URL: <link>
  Parents: Mykhailo Koval, farmer, house no. 15, and Anna (née Senyk).
  Godparents: Petro Senyk, Maria Senyk. Midwife: Kateryna Hnatyshyn.
  Note: godfather's surname hard to read (Senyk or Senko), screenshot attached.
  Transcription (Latin, as written): "Joannes ... parentes Michael Kowal agricola ..." Translation: "Ivan ... parents Mykhailo Koval, farmer ..."
- Identification: likely the Ivan in the user's tree. Name, father's name, village match;
  tree says b. 1873. Confidence: probable. Discrepancy flagged.
```

### Source catalogue (`source-catalogue.md`)
One file for the whole project. For each book/collection: where it is, years, which surnames were searched in it, what share was read (e.g. "1850-1870 fully, 1871-1890 births only"), negative results (searched, nothing found), and the date checked. Don't re-read what is already done unless the user asks. Together with the registers, this lets any later session continue without repeating work.

A separate section of the catalogue logs searches in indexes and databases (Geneteka, FamilySearch, Inspector Duck and the like): the date, the database, the exact query with every name variant tried, the filters (place, years, record type) and the result, including "nothing found". Check this log before searching again.

## What goes into the tree
- Facts and relationships rated **proven**, each with its original source (the record itself, not a register). Small confirmed details count too: godparent, witness, surety, residence, occupation, house number, religion, cause of death.
- Probable links and hypotheses go in only with the user's agreement and their tag. Otherwise they stay in the register.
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

Write the tags in the user's language, exactly as saved in `conventions.md` (see Language). Convert other wordings ("according to relatives", "[ASSUMPTION]", a [DOCUMENT]-style tag on proven facts and the like) to these tags, as part of Stage 1b. For living people only convert existing marks to this format; change nothing else.

## Data format
The same rules for every tree and every register, so the tree reads one way and searches and matches work. `conventions.md` holds the project's choices.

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
- In registers use one date format, saved in `conventions.md` (default DD.MM.YYYY).

### Places
Which name goes in the place field depends on where the tree is kept.

**Default, for every tree and register:** the place as it was at the date of the record: historical name, then district/county, province and the state of that time. Example: "Zhovkva, Zhovkva county, Galicia, Austria-Hungary". Write the historical name in the language chosen in `conventions.md`. Don't put the modern name in brackets in the place field: write it as a separate line in the fact's description, e.g. "Now: Zhovkva, Lviv oblast, Ukraine" (in the user's language).

**MyHeritage, only if the user asks:** MyHeritage's map and place tools work only with modern names. If the user wants the map, put the modern place in the place field, in the standard form MyHeritage suggests, and the historical place as a separate line in the description, e.g. "Then: Zhovkva, Zhovkva county, Galicia, Austria-Hungary". Record the choice in `conventions.md` and keep it for the whole tree.

For all trees:
- Check the administrative belonging yourself against the place's history before writing it; never leave notes like "to verify" in the place field.
- `places.md` keeps one exact string for each place and period, with the years it applies, the spellings in other languages and the modern name (in MyHeritage's form if the tree is there). Copy the strings from there, so the same village is always written the same way.

### Citations
- From specific to general: the record (type, date, names, record number), the book (archive, reference, years, parish), frame/page, a direct URL to that frame, and the date accessed.
- Keep each archive's own reference system, so the file can be ordered: fond-opys-sprava-folio for archives of the former USSR, written with the tree's language abbreviations (in Ukrainian: ф., оп., спр., арк.); the archives' own systems for Polish, Austrian, German and other archives (e.g. zespół and sygnatura in Poland).
- Use the same archive abbreviations throughout; keep the list in `conventions.md`.

## Working files are not sources
- Registers, the source catalogue, the surname index, `places.md`, `conventions.md`, `normalization-log.md`, `questions.md` and any other files made during the research are working notes for the research only. They are not sources and are not for publication.
- Never cite or link them as a source in anything published or shared: an online tree, a GEDCOM, a report or article for relatives or others. Cite the original record instead, as Citations says.
- This covers source fields and notes on tree profiles too: no "see register", "per source catalogue" or links to working files.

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
- Keep unconfirmed candidates and gaps the archives can't close in `questions.md`, each with a link to the record and one specific question.
- Check questions against the tree first: don't ask what it already clearly states.

## Reports
Short: what was found, what is proven, what is only a hypothesis, where you looked and what isn't online, and the proposed next step. Propose the next step rather than waiting.
