# Week 3 Pipeline Decisions

Pathway used: A (PDF/TXT document pathway). Notebook: `notebooks/week3_pipeline.ipynb`.
Diagram: `docs/week3_pipeline_diagram.png`.

## 1. Topic 2 requirements this data supports

Fill this in from `docs/week2_requirements.md`. The notebook does not contain requirement IDs, so I have not guessed them.

| Requirement ID | Needed information | Source used | Why it fits |
| --- | --- | --- | --- |
| FR__: [fill in] | [e.g. flood facts per district] | `flood_impact_2024.pdf` | [fill in] |
| RAI__/NFR__: [fill in] | [e.g. source identity, repeatable update] | Same PDF + manifests | Source hash and manifest give traceability |

## 2. Selected source

| Item | Detail |
| --- | --- |
| File | `flood_impact_2024.pdf` (in `data/raw/`) |
| Type | Unstructured text, PDF |
| Size | 18,599,560 bytes, 874 pages |
| SHA-256 | `97ce9b9416f77ba1bd95275c6e3009b0f5f6f39d8cfef50e96e885a854087071` |
| Content seen | Malay text with an English title ("Study on Impact of Floods"), report title "Laporan Khas Impak Banjir di Malaysia 2024" |
| Version / owner | Not verified (the manifests record "Not verified") |
| Access / rights | Not verified. Check before sharing or pushing to GitHub |

## 3. Part B comparison and evidence

Both methods used the same cleaned text and the same size of 500 characters.

| Approach A: fixed-size | Approach B: paragraph-aware | Observed evidence | Selected |
| --- | --- | --- | --- |
| Cuts every 500 characters | Groups paragraphs up to 500 characters, only cuts inside a paragraph if it is longer than 500 | Extracted 1,276,932 characters, cleaned 1,204,757 characters. Fixed gave 2,410 chunks, paragraph-aware gave 2,441 chunks. The first 180 characters of the first chunk were the same in both | Paragraph-aware |

**Benefit:** by design, paragraph-aware chunking only starts a new chunk at a paragraph break unless the paragraph is too long, so it should cut sentences in the middle less often than fixed-size chunking.

**Accepted limitation:** the notebook only compared chunk counts and the first chunk. I did not measure how many chunks cut a sentence in half. The two counts are very close, which may mean many text blocks are longer than 500 characters and fall back to fixed cutting. I have not checked this.

## 4. Chosen preparation configuration

- Text extraction: `pypdf` `PdfReader`, page by page, joined into one text
- Cleaning: replace runs of spaces and tabs with one space, then strip the ends
- Chunking: paragraph-aware, 500 characters (`CONFIG_A = {"chunk_size": 500, "method": "paragraph-aware"}`)
- Not done in V1: OCR, embeddings, vector index, language handling

## 5. Accepted limitations

- `page` is `None` in every record, so a chunk cannot point back to a page number.
- The first chunk shows doubled letters in a heading ("BBAAHHAAGGIIAANN 22"). This is extraction noise and I kept it as it is.
- Chunk size 500 was not tuned.
- Only text was checked. I did not inspect tables or charts in the PDF.
- Part C did not print its chunk count. The console only showed `Inputs: 1 | Outputs: 1`.

## 6. ETL or ELT

ETL. The text is cleaned and chunked first, and only the prepared result is stored. The raw PDF stays unchanged in `data/raw/`.

## 7. Batch or streaming

Batch. There is one fixed PDF and the pipeline runs once on demand. Nothing arrives continuously. Cell 9 reruns the whole batch to check it gives the same result.

## 8. Output location

| Stage | Output |
| --- | --- |
| Part B | `data/processed/prepared_text.jsonl` (2,441 records, 1,807,992 bytes) and `data/week3_manifest.json` |
| Part C | `data/pipeline_v1/documents/prepared_text.jsonl` and `data/pipeline_v1/documents/pipeline_manifest.json` |

The record fields are different between the two. Part B records have `record_id`, `text`, `source` (relative path), `source_sha256`, `processing` and `page`. Part C records have `id`, `source` (full path), `text` and `page`. In Part C the source hash is stored in `pipeline_manifest.json` instead of in each record.

## 9. Stage contracts

| Stage | Contract / evidence | Failure response |
| --- | --- | --- |
| Ingest | `resolve_source()` finds the chosen file under `data/raw/` | `FileNotFoundError`, run stops |
| Inspect | PDF opens and has extractable text. Pages and characters are counted | `ValueError` if no text (scanned PDF may need OCR), run stops |
| Prepare | Cleaning and paragraph-aware chunking give at least one chunk and write `prepared_text.jsonl` | `ValueError` if no chunks, run stops |
| Validate | Output file exists and is not empty. Output SHA-256 and size are recorded | `FileNotFoundError` or `ValueError`, run stops |
| Record lineage | `pipeline_manifest.json` links the source path and hash to the output | No manifest is saved if an earlier stage failed |

## 10. Repeatability evidence

Cell 9 ran the pipeline again and printed `PASS: documents - source fingerprints, prepared outputs and mappings match`. This is a smoke test on the same Colab session. It is not proof of full reproducibility on another machine.

## 11. Provenance and access caveat

- Source version and access rights are "Not verified" in both manifests.
- A SHA-256 hash only proves which file was used. It does not prove permission to share it or that the data is good quality. Quality checks are for Topic 4.
- Files in `/content` in Colab are temporary. Download the outputs before the runtime resets.
- The PDF is 18.6 MB. Check its rights before committing it to a public GitHub repository.
