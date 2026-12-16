# Document ingestion and response generation

[Overview](../README.md) · [System architecture](architecture.md) · [Evaluation](evaluation.md)

Botzy turns PDFs into searchable passages, retrieves evidence for a question, and returns a response with references users can inspect. Each stage must preserve enough context to keep a useful sentence from becoming a misleading fragment.

![Document preparation and question-answering pipeline](../assets/diagrams/retrieval-pipeline.svg)

## Preparing documents for search

1. **Register the document and extract its text.** An authorized upload creates a document record associated with the original PDF. PyMuPDF reads native text; local OCR supports qualifying scanned content. Table-aware processing attempts to preserve labels, units, and values together. Extraction warnings travel with the text so uncertain layouts are not silently treated as reliable evidence.
2. **Create passages with traceable context.** Page-aware splitting produces overlapping passages that are practical to search and send to a model. Overlap retains nearby context around passage boundaries; headings and relevant table context help preserve meaning. Each passage keeps references to its filename, page, and position in the source.
3. **Build the searchable representation.** Gemini embeddings represent passages as vectors stored in Chroma. Eligible unchanged vectors can be reused, and duplicate passages retain their surviving source references. A replacement index becomes available after verification; the [architecture notes](architecture.md#build-replacement-indexes-separately) explain how updates remain consistent.

Separating upload from indexing makes processing state visible to the user and allows a failed build to be handled without presenting an unfinished knowledge base as ready.

## Answering a question

1. **Establish the question’s context.** The request is scoped to an authorized bot. A limited amount of conversation context helps interpret follow-up questions; an unclear reference can lead to clarification. Earlier conversation provides context rather than new documentary evidence.
2. **Retrieve and select evidence.** The question is embedded and compared with that bot’s indexed passages. Lightweight word matching supplements semantic similarity before relevant passages are selected. This balances meaning-based search with matching specific terms, while keeping the model’s input focused.
3. **Choose a response path.** When the available evidence is too weak, Botzy can return an insufficient-information response before generation. Other limited cases can produce clarification or an uncertainty notice. Otherwise, Gemini receives the selected passages as supporting data, separately from application instructions, and generates an answer from that context.
4. **Return an inspectable result.** The response includes available filenames, page references, source previews, and retrieval diagnostics. Source availability and access are checked before delivery, as described in the [architecture](architecture.md#keep-authorization-with-application-state). These references let a user compare the answer with the wording it relied on.

## Design trade-offs and limitations

| Decision | Benefit and remaining limitation |
|---|---|
| Preserve page and table context | Makes sources easier to inspect and reduces isolated-value errors. OCR and layout extraction can still misread or omit information. |
| Select a focused context | Limits model input and irrelevant material. A shorter selection can also omit an important exception or qualification. |
| Check evidence before generation | Provides a fallback when support appears weak. Similarity measures relevance, not whether every fact needed for the answer is present. |
| Return source references | Supports verification by the reader. A model can still omit a condition or attach a source label to the wrong claim. |

These mechanisms describe the current local implementation; [deployment scope](architecture.md#scope-and-limitations) is documented with the system architecture. The [evaluation](evaluation.md) separates retrieval coverage, answer resolution, token use, and latency rather than treating them as one measure of quality.

For academic background, see [Lewis et al., *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*, NeurIPS 2020](https://arxiv.org/abs/2005.11401).
