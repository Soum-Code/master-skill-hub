# gemini-embeddings-rag

> Use this skill when building retrieval-augmented generation (RAG) with the Gemini API: generating and searching embeddings, choosing a vector database, or using the managed File Search tool. Covers gemini-embedding-2, gemini-embedding-001, chunking, similarity search, File Search stores, metadata filters, and citations in Python and TypeScript.

| | |
|---|---|
| **ID** | `google-gemini/gemini-skills:gemini-embeddings-rag` |
| **Pack** | AI / ML Engineering |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) |
| **License** | Apache-2.0 |
| **Size** | 108 lines in SKILL.md, 2 file(s) |

## When to use it

- Use this skill when building retrieval-augmented generation (RAG) with the Gemini API: generating and searching embeddings, choosing a vector database, or using the managed File Search tool.

## What it says up front

> Before writing embedding or File Search code, fetch these agent-readable sources for current SDK signatures, parameters, limits, supported formats, and pricing:

## How it is structured

The skill's own section headings, in order:

- Read the live documentation first
- Choose the right retrieval approach
- Current embedding models
- Embedding design
  - Dimensions and index consistency
  - Retrieval formatting and task types
  - Chunking and vector operations
  - Minimal embedding calls
  - Batch safely
- File Search
- Common pitfalls

## What it bundles

- reference docs: `references/file_search.md`

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [huggingface/skills:huggingface-datasets](huggingface-skills-huggingface-datasets.md) - Use this skill for Hugging Face Dataset Viewer API workflows that fetch subset/split metadata, paginate rows, 
- [affaan-m/ECC:knowledge-ops](affaan-m-ecc-knowledge-ops.md) - Knowledge base management, ingestion, sync, and retrieval across multiple storage layers (local files, MCP mem
- [example-skills:mcp-builder](example-skills-mcp-builder.md) - Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with externa
- [affaan-m/ECC:scientific-db-pubmed-database](affaan-m-ecc-scientific-db-pubmed-database.md) - Direct PubMed and NCBI E-utilities search workflows for biomedical literature, MeSH queries, PMID lookup, cita

## Invoke / install

- Invoke: `/google-gemini/gemini-skills:gemini-embeddings-rag`
- Install: `python skills/skill-vetter/scripts/install.py google-gemini/gemini-skills --path skills/gemini-embeddings-rag --commit f4f25e3c8b55af599231b0a00f97dfd56d031cb2 --expect-tree e455ee8159cdf6f73e0d4c654d2d4524330fddd1e4ad88046ff6d8320cfca1cc --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
