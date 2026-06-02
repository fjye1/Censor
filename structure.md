Directory Tree

├── main.py                  # Entry point / orchestrator
├── config.py                # Council configs, regex patterns, LLM settings
│
├── routes/                  # Separate Selenium scrapers per council
│   ├── base_route.py        # Abstract base class all routes inherit
│   ├── council_a.py
│   ├── council_b.py
│   └── council_c.py
│
├── pipeline/                # Shared pipeline — same for every council
│   ├── downloader.py        # Save PDF to disk
│   ├── parser.py            # PDF → plain text
│   ├── extractor.py         # Regex for £ values + capture surrounding text
│   ├── trimmer.py           # Local LLM call — trim/clean the paragraph
│   └── classifier.py        # Second LLM call — does it match our criteria?
│
├── storage/
│   ├── pdfs/                # Raw downloaded PDFs
│   └── results/             # Final matched + classified results
│
└── models/
    └── result.py            # Dataclass / schema for a result record
Notes
Key Design Decisions
base_route.py — abstract class with a single run() -> str method that returns a pdf path. Every council route implements it differently but the orchestrator doesn't care.
extractor.py — regex finds all £ values, slices a window of text either side (configurable, e.g. ±500 chars), and returns a list of Match objects.
trimmer.py — LLM 1 (local, e.g. Ollama) takes the raw window and returns just the relevant sentence/paragraph. Keeps the classifier prompt clean.
classifier.py — LLM 2 takes the trimmed paragraph and answers a structured yes/no with a reason — "Is this an upcoming capital project?"
config.py — drives everything. Councils are just entries in a list, each pointing to their route class, so adding a new council is one config entry + one route file.