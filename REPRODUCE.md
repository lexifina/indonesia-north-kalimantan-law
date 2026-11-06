# How this repository was made (North Kalimantan (Indonesia))

This file is written by the build on 2026-11-06, the day the source data was retrieved.

## Sources

| Source | Address | Retrieved | Licence |
| --- | --- | --- | --- |
| JDIH Kabupaten Malinau (Bagian Hukum Sekretariat Daerah Kabupaten Malinau): Peraturan Daerah, each the published copy (salinan) as a PDF with a text layer | <https://jdih.malinau.go.id> | 2026-11-06 | Peraturan Daerah of Kabupaten Malinau as published (salinan) on https://jdih.malinau.go.id. Undang-Undang Nomor 28 Tahun 2014 tentang Hak Cipta, Pasal 42: "Tidak ada Hak Cipta atas hasil karya berupa: a. hasil rapat terbuka lembaga negara; b. peraturan perundang-undangan; c. pidato kenegaraan atau pidato pejabat Pemerintah; d. putusan pengadilan atau penetapan hakim; dan e. kitab suci atau simbol keagamaan." (There is no copyright in ... b. laws and regulations.) A Peraturan Daerah Kabupaten/Kota is one of the peraturan perundang-undangan listed in Pasal 7(1) huruf g of Undang-Undang Nomor 12 Tahun 2011. |

Every word of law in this repository comes from these sources. Lexifina reads them and records each act's dated versions, and the laws that made each change, in one corpus file. This repository is built from that file.

## What is in it

| Act | Title | Versions | Span |
| --- | --- | ---: | --- |
| `regencies/malinau/perda-2024-002-penguatan-dan-pemajuan-kebudayaan` | PERATURAN DAERAH KABUPATEN MALINAU NOMOR 2 TAHUN 2024 TENTANG PENGUATAN DAN PEMAJUAN KEBUDAYAAN | 1 | 2024-03-19 to 2024-03-19 |
| `regencies/malinau/perda-2024-004-penyelenggaraan-ketenagakerjaan` | PERATURAN DAERAH KABUPATEN MALINAU NOMOR 4 TAHUN 2024 TENTANG PENYELENGGARAAN KETENAGAKERJAAN | 1 | 2024-05-20 to 2024-05-20 |
| `regencies/malinau/perda-2024-012-pemberian-insentif-dan-atau-kemudahan-investasi-kepada-masyarakat-dan` | PERATURAN DAERAH KABUPATEN MALINAU NOMOR 12 TAHUN 2024 TENTANG PEMBERIAN INSENTIF DAN/ATAU KEMUDAHAN INVESTASI KEPADA MASYARAKAT DAN/ATAU INVESTOR | 1 | 2024-12-27 to 2024-12-27 |
| `regencies/malinau/perda-2025-004-tata-cara-penyelenggaraan-cadangan-pangan-pemerintah-daerah` | PERATURAN DAERAH KABUPATEN MALINAU NOMOR 4 TAHUN 2025 TENTANG TATA CARA PENYELENGGARAAN CADANGAN PANGAN PEMERINTAH DAERAH | 1 | 2025-09-11 to 2025-09-11 |
| `regencies/malinau/perda-2025-010-kesehatan-ibu-dan-anak` | PERATURAN DAERAH KABUPATEN MALINAU NOMOR 10 TAHUN 2025 TENTANG KESEHATAN IBU DAN ANAK | 1 | 2025-12-31 to 2025-12-31 |
| `regencies/malinau/perda-2025-011-program-milenial-mandiri` | PERATURAN DAERAH KABUPATEN MALINAU NOMOR 11 TAHUN 2025 TENTANG PROGRAM MILENIAL MANDIRI | 1 | 2025-12-31 to 2025-12-31 |
| `regencies/malinau/perda-2025-013-penyelenggaraan-penanaman-modal` | PERATURAN DAERAH KABUPATEN MALINAU NOMOR 13 TAHUN 2025 TENTANG PENYELENGGARAAN PENANAMAN MODAL | 1 | 2025-12-31 to 2025-12-31 |

The build made 7 commits:

| Commits | Kind |
| ---: | --- |
| 7 | first version of an act |
| 0 | one law on its in-force day |
| 0 | changes no amendment note explains, credited to the publisher |

Other counts:
- 0 commits on the branch `future`: laws not yet in force on 2026-11-06.
- 0 commits dated 1 January 1970: in force before 1970, with the real day in their `In-force` trailer.
- 8 laws in the record.
- 14 tags.

## Dates

Each commit is dated at noon (Asia/Makassar) on the day the change took effect. The other dates, enacted and published, are trailers.

When a law gives no date of its own, the default rule applies: A Peraturan Daerah takes effect on the day its last Pasal names; almost always "mulai berlaku pada tanggal diundangkan", the day it is promulgated in the Lembaran Daerah. https://jdih.malinau.go.id

## How the history is built

`tools/build.py` turns the corpus into this history in one pass: one commit per law, on the day it took effect. The same corpus always gives the same commit hashes. `tools/check_repo.py` reads every version back from git and compares it with the corpus. `tools/on.py` shows the law as it stood on any date. The corpus format is described in `tools/SCHEMA.md`.

- Corpus: sha256 `2744ba4746bfa6f58d9c09b8e3f97d9cb1dc76a2c982cb559732609155c4fa43` (329873 bytes).
- Builder blob hashes (`git hash-object`): `build.py` `3024ff164c261807dfc4d5b7b1b4a2cde4357da1`, `check.py` `5d719354ea4c62d240c93d2cae446307d81d9e81`, `on.py` `aff48cf1b68d50c7ba8f399ca32261871c301824`.
- Python 3.12.10; git version 2.46.0.windows.1.

## Checks

7 versions of 7 acts read back from git on the day each took effect and on the day before: 0 mismatches. Trailers: 0 commits whose trailers git cannot parse. Health: 0 merge commits on main, 0 commit dates that go backwards, 0 commits dated after the build.

No second build of this corpus has been compared yet.

## Decisions made by hand

- Oldest version available: each Peraturan Daerah is one version, its text as enacted (the published copy, salinan), credited to the JDIH publisher (first_law null), not to an amending law. An amending Perda is recorded as an act of its own; its changes are not replayed into the Perda it amends, and a repeal is not applied.
- Dated by the day the Perda takes effect under its own last Pasal: the promulgation day (diundangkan, printed in the closing) when it says "mulai berlaku pada tanggal diundangkan", or the calendar day it names. A Perda whose commencement is a period or another event is left out for now.
- Parts are added oldest first, so each part only adds history after the last one.
- Units: a-pembukaan (heading, preamble, enacting words), one file per Pasal (chapter, part and paragraph headings printed between two Pasal stay at the end of the earlier one, in printed order), z1-penutup (promulgation order, signatures, Lembaran Daerah number, certification), z2-penjelasan (the elucidation) and z3-lampiran (the annex) where printed. One paragraph per line.
- Left out of the text: page numbers and the "SALINAN" stamp line. Text-layer PDFs only (no OCR): scans are left out.
- Every Perda is checked by a second PDF reader (pdftotext): each paragraph of the record, letters and digits only, must be one unbroken stretch of the PDF, and together they must cover the whole PDF with nothing left over except page numbers and the stamp. A Perda that fails is left out.

## What AI did and did not do

The scripts that read the sources and build this repository were written by Claude Code running Claude Opus 5.5 (`claude-opus-5-5`) under Lexifina's direction.

No model wrote, translated or corrected legal text. No model runs at build time. Every word of law in this repository comes from the official sources above.

The commit messages are written by `build.py` from the source data.

Model use at data-build time:
- Claude Code (claude-opus-5-5) wrote Lexifina's code and chose the sources. No model output is used as legal text or dates: every word comes from the PDFs published on JDIH.
