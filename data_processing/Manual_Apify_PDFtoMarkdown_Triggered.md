# Turn an English or Russian PDF into Markdown chunks with page citations

Use this workflow when a manual, packing list or delivery record mixes digital text with scanned pages. It returns one n8n item per passage. Each item retains its original page, extraction method and a stable key for indexing. You can inspect the results before connecting a knowledge base. The workflow uses one Apify Actor and requires no language model or database.

**Cost per manual run.** The bundled two-page demo costs **$0.006** at the base rate of $0.003 per readable page. The workflow requests at most ten distinct pages and sets `maxTotalChargeUsd` to **$0.03**. Repeated runs can incur new charges. Check [current Actor pricing](https://apify.com/mndgns/pdf-text-ocr-pages/pricing) before running.

## Run the sample

1. Import [workflow.json](Manual_Apify_PDFtoMarkdown_Triggered.json) into n8n. It starts with a manual trigger and has no schedule.
2. In **Extract pages with Apify**, select **Generic Credential Type → Header Auth**. Create a credential named for your Apify account. Use `Authorization` as the header name. For the value, type `Bearer`, a space, then your Apify API token. Keep the token in the credential store.
3. Leave **Choose PDF and pages** set to the demo. Click **Execute workflow**.
4. Inspect **Build Markdown chunks**. Expect two items in page order. The first page uses `native` for the packing list. The second uses `ocr` for the scanned record and includes “Поставка принята”.

## Process a document

Edit these fields in **Choose PDF and pages**.

| Field | Value |
| --- | --- |
| `pdfUrl` | Use `demo` or a direct public HTTPS file URL on port 443. The workflow rejects credentials, query strings and fragments. Choose an unencrypted PDF of up to 20 MiB and 2,000 pages that you may send to Apify. |
| `documentId` | Replace `packing-list-demo` with your own versioned key, such as `warehouse-guide-v3`. Use 1–64 letters or digits from the ASCII character set, underscores or hyphens. Start with a letter or digit. |
| `pages` | Choose one to ten pages, such as `1,3-5,9`. Page numbers start at 1. The workflow sorts and deduplicates them before sending the request. |

The Actor reads embedded text when available and uses English and Russian OCR for scans. It receives the PDF location and page settings. The workflow adds your document ID locally. Apify stores run data, and your n8n instance may retain execution details. Avoid confidential documents and links containing secrets.

## Connect a knowledge base

Attach a destination after **Build Markdown chunks**. Map these fields to your index or document store.

| Output | Suggested use |
| --- | --- |
| `chunkId` | Upsert key, for example `packing-list-demo:p2:c1`. Keep the same document ID when retrying an unchanged version. Give revised sources a new version and retire the old records when ready. |
| `text` | Plain text for search or embedding, up to 1,200 Unicode code points per passage. Passages never cross page boundaries. |
| `markdown` | A heading followed by indented literal text. This keeps markup from the PDF visible as text. |
| `citation` | A label such as `packing-list-demo · page 2 · part 1/1`. |
| `documentId`, `page`, `method`, `chunkNumber`, `chunksOnPage` | Metadata for attribution, filtering, review and ordering. |

The final items omit source URLs and download links. Keep your own mapping from document IDs to original files. Treat extracted text as untrusted content and check important numbers against the original.

## Missing pages or timeout

If any selected page is absent, duplicated or malformed, the workflow stops before emitting chunks. Open the Actor run in Apify and inspect the `OUTPUT` record for skipped pages, pending pages and the stop reason. Exclude intentional blanks or narrow the selection before retrying. A timeout can leave a run in progress. Check its status first to avoid paying twice.

The template author maintains the paid Apify Actor used in this example and earns a share of paid usage.
