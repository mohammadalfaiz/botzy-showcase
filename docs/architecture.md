# System architecture

[Overview](../README.md) · [Document pipeline](retrieval-pipeline.md) · [Evaluation](evaluation.md)

Botzy combines a document-management workspace with a chatbot that can point users back to its sources. The central engineering challenge is keeping documents, search results, and access permissions consistent as the knowledge base changes.

![Botzy application architecture and data flow](../assets/diagrams/system-architecture.svg)

## Responsibilities and boundaries

| Component | Responsibility |
|---|---|
| React workspace and embedded chat | Manage bots and documents, configure the chat experience, and inspect answers alongside their sources. |
| FastAPI services | Coordinate product workflows, authorize access, and connect document processing with retrieval and generation. |
| Relational database | Maintain users, roles, bots, document records, conversations, and index versions. |
| Document storage | Retain uploaded PDFs for processing and associate them with their document records. |
| Chroma | Store searchable passage vectors and their source references. |
| Gemini through LangChain | Embed passages and questions, then generate responses from selected evidence. |

Application services separate workflow decisions from database access and model integration. This keeps the product interface independent of retrieval details and makes the boundaries easier to test. The [document pipeline](retrieval-pipeline.md) explains the processing within those boundaries.

## Engineering decisions

### Keep authorization with application state

Signing in establishes identity; it does not grant access to every bot. The API applies bot ownership, collaboration, and public-sharing permissions to the requested operation. Search also stays within the bot’s knowledge base.

Permissions and document availability can change while a question is being answered. The local reliability implementation checks that the selected sources are still available and authorized before returning the response. Keeping these decisions tied to current application records helps prevent cached search results from outliving their authorization.

### Build replacement indexes separately

Document records and vector indexes live in different stores, so they cannot be updated through one shared database transaction. Rebuilding a working index in place would risk exposing incomplete results or losing usable knowledge after a failed rebuild.

Botzy’s local reliability implementation builds and verifies a replacement version before activating it. The last complete version remains usable where its sources are still authorized. Interrupted work can be reconciled without treating a partial build as ready. This design makes refreshes recoverable while keeping new requests tied to a consistent index version.

### Preserve references when documents change

Repeated passages can waste storage and crowd useful evidence out of search results. Eligible duplicate passages share a searchable representation while retaining their document references. Replacing or removing one document therefore does not erase a surviving reference from another authorized document.

Source identity remains connected to the document lifecycle rather than being inferred from similar text. That distinction supports both inspectable answers and reliable removal of outdated material.

## Scope and limitations

- This architecture describes the current local implementation. New index-consistency and extraction work is not confirmed deployed. The [capture notes](../assets/screenshots/README.md) distinguish live public pages from authenticated local demonstrations.
- The embedded vector store currently assumes coordinated writes within one service instance. Multi-replica operation and broader recovery/load validation remain outside the demonstrated scope.
- Revocation affects future retrieval; it cannot recall answers already delivered. Stored conversations and backups require their own retention policies. Answer-quality limitations and experimental evidence are covered in the [pipeline](retrieval-pipeline.md) and [evaluation](evaluation.md).
