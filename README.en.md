<div align="center">

<h1 align="center">OPML NOTES</h1>
**Downloadable, searchable, and portable bilingual circuit-study outlines**

Personal reading notes for the ninth edition of *The Analysis and Design of Linear Circuits*, stored as an OPML 2.0 file

[![Format](https://img.shields.io/badge/OPML-2.0-2563EB?style=for-the-badge)](https://opml.org/spec2.opml)
[![Chapters](https://img.shields.io/badge/Chapters-18-7C3AED?style=for-the-badge)](#3-content-catalog)
[![Outline nodes](https://img.shields.io/badge/Outline_nodes-3%2C227-059669?style=for-the-badge)](#4-data-overview)
[![Language](https://img.shields.io/badge/Notes-Chinese_%2B_English-EA580C?style=for-the-badge)](#2-note-content)
[![License](https://img.shields.io/badge/License-Not_provided-6B7280?style=for-the-badge)](#13-use-and-copyright-boundaries)

[中文](README.md) · [English](README.en.md) · [Download notes](<电路/线性电路分析与设计 第九版 The Analysis and Design of Linear Circuits 9th .opml>) · [Data audit](docs/readme-audit.md)

</div>

---

## 1 Project scope

OPML is an XML-based exchange format for hierarchical outlines. This repository uses it to preserve personal reading notes for migration and continued editing across OPML-compatible tools [1]

The repository currently contains one note set covering 18 chapters and 6 appendices from the ninth edition of *The Analysis and Design of Linear Circuits*

This is a study index and review aid, not the textbook, a solution bank, or a circuit-simulation project

## 2 Note content

<div align="center">

![Outline overview of the linear-circuits notes](docs/assets/readme/linear-circuits-notes-overview.png)

Figure 2.1 Outline overview of the linear-circuits notes

</div>

The outline keeps Chinese concepts, English terminology, formula reminders, and chapter summaries in one tree

The screenshot shows the chapter hierarchy and a partial expansion of Chapter 4. The OPML file in the repository is the downloadable data source

## 3 Content catalog

<div align="center">

<p><strong>Table 1 Coverage of the notes</strong></p>

<table>
  <thead>
    <tr><th>Range</th><th>Topics</th></tr>
  </thead>
  <tbody>
    <tr><td>Chapters 1–4</td><td>Introduction, basic analysis, analysis techniques, and active circuits</td></tr>
    <tr><td>Chapters 5–11</td><td>Waveforms, storage elements, dynamic circuits, sinusoidal steady state, Laplace transforms, s-domain analysis, and network functions</td></tr>
    <tr><td>Chapters 12–18</td><td>Frequency response, Fourier series, active filters, transformers, AC power, two-port networks, and Fourier transforms</td></tr>
    <tr><td>Appendices A, B, C, D, G, F</td><td>Linear equations, filter poles, learning methods, computational tools, standard values, and complex numbers</td></tr>
  </tbody>
</table>

</div>

Note: Appendix labels and order follow the source file. There is no top-level Appendix E

## 4 Data overview

<div align="center">

<p><strong>Table 2 File audit on 2026-08-24</strong></p>

<table>
  <thead>
    <tr><th>Item</th><th>Result</th></tr>
  </thead>
  <tbody>
    <tr><td>OPML files</td><td>1 file, 2,571,924 bytes</td></tr>
    <tr><td>Top-level entries</td><td>24, composed of 18 chapters and 6 appendices</td></tr>
    <tr><td>Outline nodes</td><td>3,227, including 3,225 with text</td></tr>
    <tr><td>Leaf nodes</td><td>2,627</td></tr>
    <tr><td>Maximum depth</td><td>5 levels</td></tr>
    <tr><td>Format validation</td><td>OPML 2.0, parsed successfully with Python XML</td></tr>
  </tbody>
</table>

</div>

## 5 Quick use

- Step 1: Select “Download notes” at the top of this page and save the `.opml` source file

- Step 2: Choose import in an outline, mind-map, or knowledge-management tool that supports OPML 2.0

- Step 3: Check the 24 top-level entries and Chinese text first, then verify whether the target tool understands Mubu-specific extension attributes

- Step 4: Continue editing a personal copy while retaining the repository file as a rollback point

## 6 Data flow

<div align="center">

```mermaid
%% Flow from the repository file to a reading tool
flowchart TB
    A[Download the OPML source] --> B{Tool supports OPML 2.0}
    B -->|Yes| C[Import the hierarchy]
    B -->|No| D[Read text in an XML viewer]
    C --> E[Review chapters and formula reminders]
    D --> E
    E --> F[Extend a personal copy]
```

Figure 6.1 Reading and continued-editing flow

</div>

## 7 OPML structure

<div align="center">

<p><strong>Table 3 File structure and portability</strong></p>

<table>
  <thead>
    <tr><th>Level or attribute</th><th>Repository content</th><th>Migration note</th></tr>
  </thead>
  <tbody>
    <tr><td><code>opml</code></td><td>Version 2.0</td><td>Standard root element</td></tr>
    <tr><td><code>head/title</code></td><td>Book title in English and Chinese</td><td>Standard metadata</td></tr>
    <tr><td><code>body/outline</code></td><td>Chapters, concepts, and review entries</td><td><code>text</code> has the broadest compatibility</td></tr>
    <tr><td><code>_mubu_*</code></td><td>Rich text, notes, and image references</td><td>Mubu extensions that other tools may ignore</td></tr>
  </tbody>
</table>

</div>

The OPML 2.0 specification defines the `head`, `body`, and recursive `outline` structure [1]

This file also retains `_mubu_text`, `_mubu_note`, and `_mubu_images` attributes to reduce information loss from the original export

## 8 Image-resource limitation

The source contains 1,446 nodes with image attributes and 1,924 image-path references, of which 1,903 are distinct

Those paths point to `document_image/` locations used by the exporting tool, but the repository does not contain the corresponding image directory

The chapter text and hierarchy remain readable, while formula screenshots or illustrations may appear blank after import

Figure 2.1 demonstrates the outline appearance; it does not imply that all 1,924 referenced images are included

## 9 Integrity record

<div align="center">

<p><strong>Table 4 Reproducible file digests</strong></p>

<table>
  <thead>
    <tr><th>File</th><th>SHA-256</th></tr>
  </thead>
  <tbody>
    <tr><td>OPML notes</td><td><code>3b19a7afb16b0ec53ed42145c56fed996f4d4461dbb2325b4d69c7c91f6e4cb1</code></td></tr>
    <tr><td>Archived pre-upgrade README</td><td><code>5c8d930d270b959b8f0f2d81cf1c93cc91138ccf927c361f5a9a53804f8c3bb7</code></td></tr>
  </tbody>
</table>

</div>

The pre-upgrade landing page is preserved at [`docs/legacy/README-original.md`](docs/legacy/README-original.md), and its original preview is now a local repository asset

## 10 Compatibility

Python's standard `xml.etree.ElementTree` library successfully read the root element, version, and every outline node [2]

Applications vary in their support for private extension attributes. Copy the file first and test a small set of chapters in the target tool before editing

## 11 Repository layout

```text
# Repository layout
OPML-NOTES/
├─ 电路/
│  └─ 线性电路分析与设计 第九版 The Analysis and Design of Linear Circuits 9th .opml
├─ docs/
│  ├─ assets/readme/linear-circuits-notes-overview.png
│  ├─ legacy/README-original.md
│  └─ readme-audit.md
├─ README.md
└─ README.en.md
```

Note: The tree documents file locations and contains no execution command

## 12 Privacy and safety

The repository text scan found no account, email address, access token, password, private key, or deployment endpoint

Image identifiers and relative paths inside the OPML are export data and do not expose reachable external addresses

Future contributions should remove personal annotations, study-account identifiers, cloud-share links, and screenshots containing identity data

## 13 Use and copyright boundaries

The repository currently provides no open-source license, so it grants no permission to copy, modify, or redistribute the material

The notes are personal study material. Rights in the textbook name and related material remain with their respective owners

Use the notes as a review index and verify formulas, definitions, and examples against the official textbook

## 14 Contributing

Issues are welcome for typographical errors, hierarchy defects, broken links, and verifiable formula problems

New note sets should include their source scope, OPML version, node statistics, preview image, and privacy-check result

Confirm copyright and repository-size impact before adding large binary resources

## 15 Project status

This repository is a single-file personal-notes archive. It has no application, automated test suite, release package, or hosted service

Validation on 2026-08-24 confirmed that a standard XML parser can read the file. Missing referenced images remain a known limitation

## 16 References

[1] D. Winer, “OPML 2.0 Specification,” *OPML.org*, May 24, 2007. [Online]. Available: https://opml.org/spec2.opml. [Accessed: Aug. 24, 2026]

[2] Python Software Foundation, “XML processing modules,” *Python 3 Documentation*. [Online]. Available: https://docs.python.org/3/library/xml.html. [Accessed: Aug. 24, 2026]
