# How this repository was made (Tunisia)

## The JORT texts and the Constitution (from 26 November 2026)

The laws (`lois/`), decree-laws (`decrets-lois/`), decrees (`decrets/`) and the Constitution (`constitution/`) are
added by a runner kept in Lexifina's build scripts (`scripts/tnfleet/runner/`: `tn_iort.py`, `tn_fetch.py`,
`tn_const.py`, `tn_ocr.py`, `tn_build.py`, `tn_rebuild.py`). Layout and dating rules are in [STRUCTURE.md](STRUCTURE.md).

| Source | Address | What is taken |
| --- | --- | --- |
| Imprimerie Officielle de la République Tunisienne (IORT), search of the texts of the Journal Officiel (البحث عن النص) | <http://www.iort.gov.tn/WD120AWP/WD120Awp.exe/CONNECT/SITEIORT> | For each year and kind (قانون loi, مرسوم décret-loi, أمر décret), the list of texts, then each text's page "لغتان" (two languages): the Arabic text, the IORT's French translation, the JORT issue number, date and pages |
| IORT, Constitution page (دستور الجمهورية التونسية, and 1959) | same address, menu "دستور الجمهورية التونسية" | Each chapter of the tree, each article as a row |

How it runs: one HTTP request at a time, at least one second apart, raised step by step only while the host answers
without timeouts or errors, and halved with a pause on any timeout or 5xx. The host has no robots.txt and no terms page
beyond its footer.

- Text: the HTML text the IORT serves (searched through its French interface). For a text it has only as a scan
  (most texts before 2001), the record (number, dates, JORT issue and pages) and the PDF its "Téléchargement PDF"
  gives, the French JORT issue or that text's pages, read from the PDF's text layer when it has one that reads as
  French, else locally by OCR (Tesseract 5.4, `fra`, tessdata_best, 300 dpi), and cut from the heading "Loi n° 85-112 du ..." to the signature; pages the OCR cannot read (tables
  printed sideways) are replaced by a note. No Arabic OCR model is used, so the Arabic edition is not read. Texts
  whose heading or closing formula is not found are left out and listed in the OCR state.
- History: on 5 December 2026 the history was rebuilt in the order of the days the texts took effect
  (`tn_rebuild.py`; the repository had no forks; the earlier history is kept under `refs/backup/`), and the 2014
  Constitution added from the Internet Archive's copies of legislation.tn's article pages (March 2014).
- Decrees that name a person (appointments, promotions, retirements, decorations) are individual measures, not
  rules, and are not fetched.
- Article files: lines starting "الفصل N ـ" / "Article N -" with the next number in order; the preamble and the
  closing formula are separate files. Nothing in the text is changed; the editors' amendment notes in the 1959
  Constitution are moved to `constitution/README.md`.
- Dates: see STRUCTURE.md. The deposit day of each JORT issue, which Law 93-64 counts from, is not on the IORT's
  page; the issue day is used, which gives the earliest day the text could take effect.
- Not in the record: orders (قرارات) and opinions; case law (the Court of Cassation's decision search answers 403).


This file is written by the build on 2026-11-05, the day the source data was retrieved.

## Sources

| Source | Address | Retrieved | Licence |
| --- | --- | --- | --- |
| legislation-securite.tn: Loi n° 94-36 du 24 février 1994 (consolidated text, PDF) | <https://legislation-securite.tn/wp-content/uploads/sites/5/2023/11/Loi-n°-94-36-du-24-Fevrier-1994-Fr.pdf> | 2026-10-30 | Official text; excluded from copyright by article premier of Law 94-36 as amended |
| Imprimerie Officielle de la République Tunisienne (IORT), codes en vigueur publiés sur legislation.tn, le portail national de l'information juridique | <http://www.legislation.tn/fr/recherche/codes-en-vigueur> | 2026-11-03 | Textes officiels d'ordre législatif: hors du droit d'auteur (loi n° 94-36, art. 1er, modifié par la loi n° 2009-33) |
| Imprimerie Officielle de la République Tunisienne (IORT), codes en vigueur publiés sur legislation.tn, le portail national de l'information juridique | <http://www.legislation.tn/fr/recherche/codes-en-vigueur> | 2026-11-03 | Textes officiels d'ordre législatif: hors du droit d'auteur (loi n° 94-36, art. 1er, modifié par la loi n° 2009-33) |
| Imprimerie Officielle de la République Tunisienne, Code de l'aéronautique civile, édition revue et corrigée le 19 janvier 2018 | <http://www.legislation.tn/sites/default/files/codes/aeronacivile.pdf> | 2026-11-04 | Texte officiel législatif: hors droit d'auteur selon la loi n° 94-36, article premier, modifié par la loi n° 2009-33 |
| Journal Officiel de la République Tunisienne, n° 38 du 12 mai 2009, traduction française pour information, p. 1270, loi n° 2009-25 | <https://web.archive.org/web/20160309022829id_/http://www.legislation.tn:80/sites/default/files/journal-officiel/2009/2009F/Jo0382009.pdf> | 2026-11-04 | Texte officiel législatif: hors droit d'auteur selon la loi n° 94-36, article premier, modifié par la loi n° 2009-33 |
| Imprimerie Officielle de la République Tunisienne, JORT n° 50 du 6 juillet 1993, p. 931, loi n° 93-64, article 2 | <http://www.iort.gov.tn/WD120AWP/WD120Awp.exe/CONNECT/SITEIORT> | 2026-11-05 | Texte officiel législatif: hors droit d'auteur selon la loi n° 94-36, article premier, modifié par la loi n° 2009-33 |

Every word of law in this repository comes from these sources. Lexifina reads them and records each act's dated versions, and the laws that made each change, in one corpus file. This repository is built from that file.

## What is in it

| Act | Title | Versions | Span |
| --- | --- | ---: | --- |
| `propriete-litteraire-artistique` | Loi n° 94-36 du 24 février 1994, relative à la propriété littéraire et artistique (texte consolidé) | 1 | 2009-06-23 to 2009-06-23 |
| `code-de-l-arbitrage` | Code de l'arbitrage | 1 | 2019-12-06 to 2019-12-06 |
| `code-des-assurances` | Code des assurances | 1 | 2019-12-06 to 2019-12-06 |
| `code-de-droit-international-prive` | Code de droit international privé | 1 | 2019-12-06 to 2019-12-06 |
| `code-irpp-is` | Code de l'impôt sur le revenu des personnes physiques et de l'impôt sur les sociétés | 1 | 2020-03-31 to 2020-03-31 |
| `code-de-la-nationalite-tunisienne` | Code de la nationalité tunisienne | 1 | 2020-11-12 to 2020-11-12 |
| `code-penal` | Code pénal | 1 | 2021-03-01 to 2021-03-01 |
| `code-de-la-route` | Code de la route | 1 | 2020-03-31 to 2020-03-31 |
| `code-du-statut-personnel` | Code du statut personnel | 1 | 2020-02-28 to 2020-02-28 |
| `code-des-changes-et-du-commerce-exterieur` | Code des changes et du commerce extérieur | 1 | 2019-12-06 to 2019-12-06 |
| `code-de-la-comptabilite-publique` | Code de la comptabilité publique | 1 | 2021-02-28 to 2021-02-28 |
| `code-de-deontologie-medicale` | Code de déontologie médicale | 1 | 2020-02-15 to 2020-02-15 |
| `code-des-droits-d-enregistrement-et-de-timbre` | Code des droits d'enregistrement et de timbre | 1 | 2020-01-10 to 2020-01-10 |
| `code-des-droits-reels` | Code des droits réels | 1 | 2019-12-06 to 2019-12-06 |
| `code-de-la-fiscalite-locale` | Code de la fiscalité locale | 1 | 2020-03-27 to 2020-03-27 |
| `code-des-organismes-de-placement-collectif` | Code des organismes de placement collectif | 1 | 2019-07-15 to 2019-07-15 |
| `code-des-ports-maritimes` | Code des ports maritimes | 1 | 2020-09-27 to 2020-09-27 |
| `code-de-la-poste` | Code de la poste | 1 | 2020-03-27 to 2020-03-27 |
| `code-des-droits-et-procedures-fiscaux` | Code des droits et procédures fiscaux | 1 | 2020-01-10 to 2020-01-10 |
| `code-des-telecommunications` | Code des télécommunications | 1 | 2021-01-09 to 2021-01-09 |
| `code-de-l-amenagement-du-territoire-et-de-l-urbanisme` | Code de l'aménagement du territoire et de l'urbanisme | 1 | 2019-12-06 to 2019-12-06 |
| `code-des-obligations-et-des-contrats` | Code des obligations et des contrats | 1 | 2020-09-30 to 2020-09-30 |
| `code-de-commerce` | Code de commerce | 1 | 2020-01-10 to 2020-01-10 |
| `code-de-procedure-civile-et-commerciale` | Code de procédure civile et commerciale | 1 | 2020-01-10 to 2020-01-10 |
| `code-de-procedure-penale` | Code de procédure pénale | 1 | 2020-02-28 to 2020-02-28 |
| `code-de-la-taxe-sur-la-valeur-ajoutee` | Code de la taxe sur la valeur ajoutée | 1 | 2019-12-06 to 2019-12-06 |
| `code-des-douanes` | Code des douanes | 1 | 2020-02-28 to 2020-02-28 |
| `code-forestier` | Code forestier | 1 | 2020-06-05 to 2020-06-05 |
| `code-des-societes-commerciales` | Code des sociétés commerciales | 1 | 2020-03-31 to 2020-03-31 |
| `code-du-travail` | Code du travail | 1 | 2020-09-29 to 2020-09-29 |
| `code-de-l-aeronautique-civile` | Code de l'aéronautique civile | 1 | 2009-05-18 to 2009-05-18 |

The build made 31 commits:

| Commits | Kind |
| ---: | --- |
| 31 | first version of an act |
| 0 | one law on its in-force day |
| 0 | changes no amendment note explains, credited to the publisher |

Other counts:
- 0 commits on the branch `futur`: laws not yet in force on 2026-11-05.
- 0 commits dated 1 January 1970: in force before 1970, with the real day in their `In-force` trailer.
- 2 laws in the record.
- 31 tags.

## Dates

Each commit is dated at noon (Africa/Tunis) on the day the change took effect. The other dates, enacted and published, are trailers.

When a law gives no date of its own, the default rule applies: Law 94-36 as amended by Law 2009-33 of 23 June 2009. The consolidated copy carries the amending law's date; it does not give the Official Gazette (JORT) publication date of either law. https://legislation-securite.tn/wp-content/uploads/sites/5/2023/11/Loi-n°-94-36-du-24-Fevrier-1994-Fr.pdf

## How the history is built

`tools/build.py` turns the corpus into this history in one pass: one commit per law, on the day it took effect. The same corpus always gives the same commit hashes. `tools/check_repo.py` reads every version back from git and compares it with the corpus. `tools/on.py` shows the law as it stood on any date. The corpus format is described in `tools/SCHEMA.md`.

- Corpus: sha256 `226c06dc7d75d029abf23e271b3727284896de3ba4ee57c08a7f516d7035dd3e` (5067039 bytes).
- Builder blob hashes (`git hash-object`): `build.py` `35388bee5aa05369f7da68f5a8fa015ea8d442b8`, `check.py` `5d719354ea4c62d240c93d2cae446307d81d9e81`, `on.py` `aff48cf1b68d50c7ba8f399ca32261871c301824`.
- Python 3.12.10; git version 2.46.0.windows.1.

## Checks

Not yet run for this build.

No second build of this corpus has been compared yet.

## Decisions made by hand

- Tunisia's Constitution of 2022 and its other laws are not included. The only official Arabic copy found (the Official Gazette special issue of 18 August 2022, as a PDF on arp.tn) is a scan in an ornate, fully vowelled typeface that Tesseract 5.4 (Arabic, tessdata_best) read as nonsense, and the arp.tn text-layer PDF found is garbled. No OCR output was put in the repository.
- The text is a consolidated copy hosted by legislation-securite.tn, with the amendments of Law 2009-33 already applied. It is one version, dated by the amending law (23 June 2009) because the copy does not give the Official Gazette date, and credited to loi-2009-33 as the oldest version available.
- Page headers, footers and amendment footnotes of the PDF were removed, footnote reference numbers were removed, and wrapped lines were joined. Repealed articles are kept as units whose text reads 'Abrogé par la loi n° 2009-33'.
- Official legislative texts are not protected by copyright in Tunisia (Law 94-36, article premier, as amended), so a third-party copy of this official text may be reused; the host is credited as the source of the bytes.
- Codes: each code in force that legislation.tn published as a consolidated French PDF (the IORT edition) is one current-text version. The source states the edition and the last amending law it takes into account, but not the day that law came into force, so each version is dated by the day the Internet Archive captured the file from the portal and is credited to the publisher; the last amending law is named in the version's note.
- Only the code's own articles are kept, one file per article; the promulgating law or decree printed before a code, headings of books, titles, chapters and sections, page headers, page numbers and footnotes are left out, and so are the editors' bracketed notes naming the law that added, amended or repealed an article. An article the edition prints as repealed keeps only that note.
- Codes: each code in force that legislation.tn published as a consolidated French PDF (the IORT edition) is one current-text version. The source states the edition and the last amending law it takes into account, but not the day that law came into force, so each version is dated by the day the Internet Archive captured the file from the portal and is credited to the publisher; the last amending law is named in the version's note.
- Only the code's own articles are kept, one file per article; the promulgating law or decree printed before a code, headings of books, titles, chapters and sections, page headers, page numbers and footnotes are left out, and so are the editors' bracketed notes naming the law that added, amended or repealed an article. An article the edition prints as repealed keeps only that note.
- The IORT edition's 19 January 2018 revision is editorial, not legal commencement. Its Article 142 identifies Law 2009-25 of 11 May 2009 as the latest code amendment. Official JORT no. 38 of 12 May 2009, p. 1270, publishes that law and its last page records deposit at the governorate of Tunis on 13 May 2009. Law 93-64, Article 2 (JORT no. 50 of 6 July 1993, p. 931), makes texts executable five days after deposit, excluding the deposit day, unless an express provision says otherwise. Law 2009-25 has no such exception. Counting 14, 15, 16, 17 and 18 May gives In-force 18 May 2009.
- Only the code through Article 155 is included. The seven separate decrees printed after ANNEXES are separate legal instruments and are not part of the code.
- Six article headings use uncommon French suffix spellings. Their source headings are preserved verbatim in the output, with distinct article keys; editor amendment notes and page furniture are excluded as for the earlier code parts.
- The source PDF has zero embedded images.

## What AI did and did not do

The scripts that read the sources and build this repository were written by Claude Code running Claude Opus 5.5 (`claude-opus-5-5`) under Lexifina's direction.

No model wrote, translated or corrected legal text. No model runs at build time. Every word of law in this repository comes from the official sources above.

The commit messages are written by `build.py` from the source data.

Model use at data-build time:
- Claude Code (Claude Sonnet 5.5) wrote the extraction code. No model wrote, edited or summarised legal text.
- Claude Code wrote the parser; it did not write or alter any legal text.
- Claude Code wrote the parser; it did not write or alter any legal text.
- Parser code was written with AI assistance; all legal words were extracted from the official PDF text layer.
