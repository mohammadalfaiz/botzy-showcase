# Product screenshots

[Back to the showcase](../../README.md)

The local captures show the actual Botzy frontend and application API with a fictional Cedar Studio account. Bot creation, document upload, settings persistence, and public-chat configuration used the real product routes and disposable SQLite/file stores. Local test services supplied identity and object storage; production services and credentials were not used.

| Capture | What it shows | Environment |
|---|---|---|
| [Dashboard](dashboard.jpg) | A saved chatbot in the authenticated workspace | Isolated local application |
| [Create chatbot](create-chatbot.jpg) | The creation form with fictional workshop details, before submission | Isolated local application |
| [Document workspace](knowledge.jpg) | Two successfully uploaded PDFs awaiting indexing | Isolated local application |
| [Appearance](appearance.jpg) | Saved name, welcome message, theme, and live preview | Isolated local application |
| [Embedded chat](embedded-chat.jpg) | The real iframe’s welcome screen using saved settings | Isolated local application |
| [Landing page](landing.jpg) | Built-in fictional pottery website and example conversation | [Live website](https://botzy-ai.vercel.app/) |
| [Citation demo](citation-demo.jpg) | A canned FAQ response beside its highlighted sample passage | [Public demo](https://botzy-ai.vercel.app/demo) |

## Capture scope

All captures were made on 15 December 2026 (America/Chicago). The local workspace captures are 1,400 × 1,000 pixels; the embedded frame is 446 × 620. The earlier public-page captures are 1,470 × 835. Browser capture regions trim unused page margins or isolate the iframe. No content was composited, retouched, or replaced.

The local browser signed in through the normal product form. Botzy’s authentication dependency, authorization checks, and API routes remained in use. The two fictional PDFs were submitted through the authenticated upload API because the browser extension blocked file selection. The UI then displayed their persisted document records. The runtime used an isolated copy of the frontend and read-only imports of the backend; the original project was unchanged.

Indexing and generation were not run, and no model output or processing status was simulated. The embedded capture shows only the welcome state. The public FAQ route uses product-provided canned answers and illustrative diagnostics, so that image demonstrates source-inspection UI rather than backend inference.

Cedar Studio, its documents, and `studio@example.com` are fictional. Images were reviewed for credentials, customer information, private identifiers, development details, and image metadata. Public access was disabled again, the local account was signed out, and the capture servers were stopped. Runtime code, sessions, and databases are not included in this repository.

The landing-page pottery artwork belongs to the existing product presentation. Original artwork and font files are not redistributed separately.
