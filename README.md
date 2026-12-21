# North Kalimantan (Indonesia): regency and city law history in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the local law of regencies (kabupaten) and cities (kota) in North Kalimantan, Indonesia, which global-law reads at `indonesia/north-kalimantan/regional/acts/`.

The Peraturan Daerah (Perda) of Kabupaten Malinau, as a git history: one folder per Perda, one file per Pasal (article), one paragraph per line, so `git blame`, `git log` and `git diff` work line by line. The text is the Indonesian text of each Perda as enacted, from the signed copy (salinan) its JDIH publishes.

**What is in it now:** 7 Perda, 7 dated versions from 2024-03-19 to 2025-12-31, in [`regencies/malinau/`](regencies/malinau/). It is not (yet) every Perda of these places, and no other regency or city of North Kalimantan is here yet.

It follows the shared design of [lexifina/global-law](https://github.com/lexifina/global-law).

## What this repository holds

**Each Perda as enacted, not yet a history of amendments.** JDIH publishes each Perda as its signed copy; there is no consolidated text. So each Perda is one commit holding its text as enacted ("oldest version available"), credited to the publisher, not to an amending law. An amending Perda is its own folder; its amendments are not applied to the Perda it amends, and a repeal is not applied.

| File | What |
| --- | --- |
| `a-pembukaan.md` | heading, title, preamble (Menimbang, Mengingat) and enacting words |
| `pasal-NNN.md` | one Pasal; chapter, part and paragraph headings printed before the next Pasal stay at its end |
| `z1-penutup.md` | promulgation order, signatures, Lembaran Daerah number, certification of the copy |
| `z2-penjelasan.md` | the elucidation (Penjelasan), where printed |
| `z3-lampiran.md` | the annex (Lampiran), where printed |

Folders: `regencies/malinau/<perda-YYYY-NNN-title>/`. The record holds only Perda published as a PDF with a text layer that passes the checks below; scans are left out.

## Source

- Kabupaten Malinau: [JDIH](https://jdih.malinau.go.id), each Perda as its signed copy (salinan), a PDF with a text layer. Each PDF's sha256 is recorded with its version in `data/versions.json`.

All sources are in [SOURCES.md](SOURCES.md); the terms and the legal basis for reuse (Undang-Undang Nomor 28 Tahun 2014 tentang Hak Cipta, Pasal 42 huruf b) are in [LICENSE](LICENSE).

## Dates

Each Perda is dated by the day it takes effect under its own last Pasal, at noon (Asia/Jakarta): the day it was promulgated (diundangkan, printed in its closing) when it says "mulai berlaku pada tanggal diundangkan", or the calendar day it names. Perda whose commencement is a period after promulgation or another event are left out for now.

## How it is built and checked

`tools/build.py` writes this repository from one corpus file, and the same corpus always gives the same commit hashes; `tools/on.py` shows the law as it stood on any date. Every version is read back from git on the day it took effect and must match the corpus, and a second PDF reader (pdftotext) must find every paragraph of the record in the PDF. Details and results: [REPRODUCE.md](REPRODUCE.md).

## Limits

Only each Perda as enacted: no later amendments, no consolidation, no repeal applied, Indonesian text only, and only the Perda that pass the checks. The official text is the one promulgated in the Lembaran Daerah.
