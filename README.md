# Genealogy Research skill for Claude

A Claude skill for researching ancestors and building a documented family tree from parish (metric) books, census and revision lists, and archives. It is strongest for Ukraine and the former Austro-Hungarian, Polish and Russian lands, and works for other regions through FamilySearch and place-by-place source selection.

The skill is written in English but is not tied to any language: Claude talks to you and writes its working sheets, reports and status tags in your language.

## What it does

- Asks what you already have: an existing tree, earlier research sheets or notes, documents kept at home, or just what you remember about relatives.
- Brings an existing tree to one data format before researching: names, dates, places, citations and status tags. It asks you for a GEDCOM backup first, audits the tree without changing it, asks you per category, changes only how facts are written (never what they say) and logs every change so it can be undone. It remembers which rules version the tree was brought to, so it doesn't repeat the work.
- Checks how reliable each existing fact is (document, eyewitness or family account, and who told it).
- Researches one surname branch at a time.
- Before searching a place, learns its history: which states it belonged to, old names, parishes by confession, wars, deportations and emigration. Then lists the potential sources for each region and period, beyond parish books: censuses and revision lists, confession lists, cadastres and land books, books of residents, household books, military and casualty records, resettlement lists, repression files, books of memory. Each source says what it could give and why it fits. The list grows when the tree reaches a new state, a war, a deportation, an emigration or another confession.
- Takes every fact a record gives (occupation, house number, religion, cause of death, godparents), not only the main event.
- Searches all name forms: Cyrillic and Latin, Latin/Polish/German/Russian church forms, folk names, clerk errors, surname changes.
- Reads scans cheaply: checks its log and indexes first, finds the page on small pictures, reads names and ages only from a zoomed-in entry, reads books from the Scans folder on your Google Drive through your computer (the browser is a fallback), and starts a new session for each book.
- Writes a short plan for each research question: what is known, which sources could answer it, what will count as proof.
- When a direct line breaks off, searches the person's family, godparents, witnesses and neighbours.
- Rates every record as evidence (original or derivative source, primary, secondary or undetermined information, direct, indirect or negative evidence) and follows the Genealogical Proof Standard: a family link counts as proven only when a record states it and every namesake has been ruled out.
- Links every fact to the exact page and names the record, in the sheet and in the online tree.
- Cites only what it actually saw: a fact found only in an index stays unproven until the scan is checked.
- Keeps one research spreadsheet per tree on Google Drive: a tab per branch with a row per record and full archive citations, an index of people, a log of books read and database searches (including searches that found nothing), questions, settings and a change log. A shared sheet of places, potential sources and archive catalogue is reused by every tree.
- Treats DNA matches as clues that need records, and knows when recent civil records move from registry offices to archives in Ukraine, Poland, Russia, Germany and Czechia.
- Puts only proven facts into the tree, each cited to the original record. Hypotheses and family accounts are marked with status tags and added only with your agreement. A fact with no tag is proven.

## Install

### Claude.ai and Claude Desktop

1. Download `genealogy-research.zip` from the [latest release](../../releases/latest), or zip the `genealogy-research` folder yourself (the zip must contain the folder, not just the file).
2. Open **Settings > Capabilities** and make sure **Code execution and file creation** is on.
3. Under **Skills**, choose **Upload skill** and select the zip.
4. Turn the skill on.

Menu names can differ between app versions. See Anthropic's help article "Using Skills in Claude" if you can't find them.

### Claude Code

Copy the skill folder into your skills directory:

```bash
# for all your projects
git clone https://github.com/BIZMONT/genealogy-research-skill.git
mkdir -p ~/.claude/skills
cp -r genealogy-research-skill/genealogy-research ~/.claude/skills/

# or for one project only
mkdir -p .claude/skills
cp -r genealogy-research-skill/genealogy-research .claude/skills/
```

Restart Claude Code. The skill loads when you ask about ancestors or a family tree.

## How to use

Start a chat and say what you want, for example:

- "Help me find my great-grandfather's family. He was born around 1890 near Ternopil."
- "Here is my GEDCOM file. Check which facts are documented and continue the research."
- "Let's continue the research on My Tree." (finds the Genealogy Research folder on Google Drive; needs the Google Drive connector)

Claude will ask questions first, then propose a plan.

## Where the work is kept

With a Google Drive connector, everything goes into one folder:

```
Genealogy Research/
  Sources and Places        Regions, Places, Potential Sources, Archive Catalogue, Archives, Given Names
  <Tree>/
    <Tree> Research         Index, a tab per branch, Searches, Questions, Settings, Change Log
    <Tree> Proofs           proof arguments and transcriptions
    Scans/                  downloaded books and screenshots of records
    Backups/                dated GEDCOM exports
```

One tree is one research. Sources and Places holds what exists in archives and online for each region and period, so other trees from the same region reuse it. The columns of every tab are defined in the skill. Without Drive, the same tabs are kept as CSV files in the working folder.

These are working notes, not sources: the skill never cites or links them in a published tree, GEDCOM or report, only the original records.

The folder `genealogy-research` also holds `source-types.md`, a reference of record types beyond parish books by era, country and life event.

## Contributing

Suggestions for sources in other countries and corrections are welcome. Open an issue or a pull request.

## License

MIT, see `LICENSE`.
