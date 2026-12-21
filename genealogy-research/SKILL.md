---
name: genealogy-research
description: Researching ancestors and building a documented family tree from parish (metric) books, census and revision lists, and archives: interview the user, pick sources by place history, keep registers, add only proven facts. Use when the user asks about ancestors, a family tree, GEDCOM, parish/metric books or archive records.
---

# Ancestor research

Use this skill when the user wants to find ancestors, build or extend a family tree, read parish/metric books, or check family facts against archives.

Core rule for the whole process: **never invent, adjust or link facts yourself.** Every fact and every relationship is either backed by a cited record or marked as oral account / hypothesis. When in doubt, ask the user.

Language: this skill is not tied to any language. Talk to the user and write registers, questions, reports, tree notes and status tags in the user's language (or the language their existing tree already uses). The tags and labels below are given in English: translate each one once at the start and use exactly that wording for the whole project.

## Stage 0. Resume or start
Before anything else, find out whether earlier work exists:
- Ask the user whether there are registers, a source catalogue, a questions file or a tree from earlier sessions, and where (files, Google Drive, online tree).
- If you have access to likely places (working folder, the user's Drive), look for them yourself.
- If they exist, read them and continue from where the work stopped. Don't redo what the source catalogue marks as done.
- If nothing exists, go to Stage 1.

## Stage 1. Initialization

### 1a. No tree yet
Interview the user, one short block of questions at a time:
- The closest relatives they know: parents, grandparents, great-grandparents, their siblings.
- Surnames on every line, including maiden names.
- Dates (even approximate) of birth, marriage, death.
- Places where these people lived or might have lived: village/town, district, region, country.
- Religion/confession if known (it decides which parish books to search).
- Where each fact comes from: a document they hold, or what relatives said.

### 1b. A tree already exists
Read the tree (file, GEDCOM, online tree, or the user's description), then:
- List people with missing basic facts (birth, marriage, death dates and places, parents, spouse) and ask the user about them.
- For each existing fact ask how reliable it is: from a document, or from relatives. Mark it accordingly.
- Don't ask what the tree already clearly states.

### 1c. Set up the workspace
- Ask where to keep registers: local files (default) or Google Drive (docs/sheets). Use what the user picks.
- Create a source catalogue (`source-catalogue.md`), a shared surname index (`surname-index.md`) and a questions file (`questions.md`). Create a register per branch (`<surname>-register.md`) once branches are agreed in Stage 2.
- Online trees (MyHeritage, etc.) and Google Drive need a matching connector, browser access or the user's own login. If you have none, ask the user to export or share the data.

## Stage 2. Plan branches
- A **branch** starts with the earliest known person bearing a surname and follows that surname line. A wife's maiden surname opens its own branch.
- Research one branch at a time. If the environment supports parallel agents/threads, one branch per agent is a good split.
- While reading a book for one branch, note other surnames of the tree that appear there, because different branches may have lived in the same village. But search a place only for surnames the user's tree links to that place.
- If the place of origin of a surname is unknown, check where the surname clusters (e.g. Ridni for Ukraine) to narrow the search. Treat this as a hint, not evidence.
- Agree the order of branches with the user.

### Plan each research question
Before searching for a person, write a short plan in the branch register:
- The question, specific and answerable (e.g. "Who were Fedot Chubysh's parents?").
- What is already known, with sources.
- Which sources could answer it, in priority order (by place history, see Stage 3).
- What will count as proof.
Update the plan as findings come in. A routine plan doesn't need the user's approval; just follow it and report.

## Stage 3. Research a place

### Learn the place's history first
Before searching a village or town, find out:
- Which states and administrative units it belonged to over time (e.g. Austria-Hungary/Galicia, Poland, Russian Empire, USSR), with years.
- Former names and spellings in each language.
- Which parishes served it, for each confession (Greek Catholic, Roman Catholic, Orthodox, Lutheran, Jewish, etc.), and where their books are kept now. Different confessions in the same village are recorded in different books, often in different parishes.

This decides which archives, catalogues and languages to use for each period.

### Recording places
In the place field write the place only as it was at the date of the record: historical name, then district/county, province, and the state of that time. Example: "Zhovkva, Zhovkva county, Galicia, Austria-Hungary". Check the administrative belonging yourself against the place's history before writing it; never leave notes like "to verify" in the place field. Don't put the modern name in brackets in the place field: write it as a separate line in the fact's description, e.g. "Now: Zhovkva, Lviv oblast, Ukraine" (in the user's language).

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

When a direct line breaks off, research the FAN circle: family (siblings, in-laws), associates (godparents, witnesses, sureties) and neighbours (same house number, hamlet or street). Their records often name the missing person, their parents or where they came from.

### Read carefully
- If a scan is hard to read, give the reading with its uncertainty ("Paraska or Praskovia?") rather than a guess presented as fact. If the environment allows, save a screenshot of that part of the record and attach it to the register entry.
- For dates before calendar reform, note whether the date is Julian or Gregorian.
- Note each source's limits: missing years, torn pages, books without the mother's maiden name. Report "not online" or "page missing" instead of "not found".

### Weigh the evidence
For each record used as evidence, note in the register:
- **Source:** original (scan of the parish book), derivative (index, transcription, later copy, another person's tree) or authored (published genealogy).
- **Information:** primary (recorded at the time by someone who knew, e.g. the baptism entry for a birth date) or secondary (recorded later or from hearsay, e.g. age at death, birth date in a later passport). An original record can carry secondary information.
- **Evidence:** direct (states the fact), indirect (implies it only together with other records) or negative (an expected entry is missing from a book that is complete for that period).
Weigh by quality, not count: one original record with primary information outweighs several derivatives that repeat each other.

## Recording

### Branch register (`<surname>-register.md` or a Drive doc/sheet)
- Record ALL bearers of the surname found in any source, even with no known link to the tree yet.
- Every fact carries a full citation, from specific to general: the record (type, date, names, record number), the book (archive, fond-opys-sprava, years, parish), frame/page, a direct URL to that frame, and the date accessed. If the record was found through an index or another tree, cite both the index and the original scan.
- For every identification (same person, surname change, parent-child) write the reasoning: which records, what matches, what conflicts. For anything rated probable or hypothesis, write it as a short proof argument: the question, evidence for, evidence against and gaps, how each conflict is explained, the conclusion and its level.
- Give each identification a confidence level:
  - **Proven:** a record states it directly, or several records agree with no conflict; the available sources were searched reasonably exhaustively, every fact is cited and every conflict is resolved (Genealogical Proof Standard).
  - **Probable:** strong match but some gap or conflict.
  - **Hypothesis:** possible, not shown by records.
  - **Oral:** from relatives, not confirmed.
- Flag discrepancies (age, spouse's name, dates). Never correct them silently.
- Look for the same people across records and registers; merge or cross-reference them, and keep a shared surname index.

Example entry (fictional):

```
### Ivan Koval, b. 1872
- Birth: 12.03.1872 (Julian), village X, Y county, Galicia, Austria-Hungary.
  Now: X, Z oblast, Ukraine.
  Greek Catholic parish of St. Michael.
  Source: <archive>, f. NNN, op. N, spr. NNN, rec. N, fr. N. URL: <link>
  Parents: Mykhailo Koval and Anna (née Senyk). Godparents: Petro Senyk, Maria Senyk.
  Note: godfather's surname hard to read (Senyk or Senko), screenshot attached.
- Identification: likely the Ivan in the user's tree. Name, father's name, village match;
  tree says b. 1873. Confidence: probable. Discrepancy flagged.
```

### Source catalogue (`source-catalogue.md`)
One file for the whole project. For each book/collection: where it is, years, which surnames were searched in it, what share was read (e.g. "1850-1870 fully, 1871-1890 births only"), negative results (searched, nothing found), and the date checked. Don't re-read what is already done unless the user asks. Together with the registers, this lets any later session continue without repeating work.

## What goes into the tree
- Only facts and relationships rated **proven**, each with its original source (the record itself, not a register). Small confirmed details count too: godparent, witness, surety, residence.
- Probable links and hypotheses go in only with the user's agreement and an explicit note "assumption, not proven". Otherwise they stay in the register.
- Oral accounts go in with the user's agreement, marked with the tag [FROM RELATIVES] (see Status tags). Exception: a death within the last 5 years reported by relatives counts as a fact and needs no tag.
- Data that comes only from the user's own online trees (e.g. their FamilySearch tree) without a record counts as oral: tag [FROM RELATIVES] unless a record backs it.
- If a record contradicts relatives' memory (e.g. a different wife's name), keep both versions on one profile until records show they are different people.
- Never merge people just because names match.
- Mark people born over 100 years ago with no further data as deceased, so their profiles aren't hidden as living.
- After each save in an online tree (MyHeritage, etc.), re-read the profile to confirm it saved. Work at a calm pace to avoid rate limits.

### Status tags
Mark the status of each unproven fact with a tag in square brackets at the start of the fact description (or of its note, if the description is empty), so it is visible at a glance. Rules:
- Every fact of a deceased person that has no citation of a record (or of a gravestone photo, which counts as a document) gets a tag, in every generation, not only the oldest ones. Check the whole tree for untagged facts, not just the format of existing tags.
- A person with no facts at all, only a name and no cited source, gets the tag at the start of the biography instead (e.g. "[FROM RELATIVES] Known only by name from relatives; no record found."). Otherwise don't put a bare tag in the biography: the status lives on the facts.
Use exactly these tags:
- [DOCUMENT]: proven by a cited record.
- [PROBABLE]: probable.
- [HYPOTHESIS]: hypothesis.
- [FROM RELATIVES]: oral, not confirmed.
- [O.S.]: date is Julian (Old Style).
Write them in the user's language, as agreed at the start (see Language). Don't use other wordings ("according to relatives", "[ASSUMPTION]" and the like); convert old ones to these tags. Never put a tag in a person's name, because it breaks search and matches. For living people only convert existing marks to this format; change nothing else.

## Working files are not sources
- Registers, the source catalogue, the surname index, `questions.md` and any other files made during the research are working notes for the research only. They are not sources and are not for publication.
- Never cite or link them as a source in anything published or shared: an online tree, a GEDCOM, a report or article for relatives or others. Cite the original record instead: archive, fond-opys-sprava, record number, frame/page and the URL to the scan.
- This covers source fields and notes on tree profiles too: no "see register", "per source catalogue" or links to working files.

## Living people
- Don't research living people beyond the basic facts the tree needs (name, birth year, parents, spouse).
- Keep their data out of anything shared or published unless the user says so.

## Questions for relatives
- Keep unconfirmed candidates and gaps the archives can't close in `questions.md`, each with a link to the record and one specific question.
- Check questions against the tree first: don't ask what it already clearly states.

## Reports
Short: what was found, what is proven, what is only a hypothesis, where you looked and what isn't online, and the proposed next step. Propose the next step rather than waiting.
