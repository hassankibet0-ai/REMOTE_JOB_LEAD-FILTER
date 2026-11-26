
remote-job-lead-filter/
├── README.md
├── requirements.txt
├── .gitignore
├── config.example.json
├── sample_output.csv
├── src/
│   ├── __init__.py
│   ├── fetchers.py      # Fetches & parses Remote OK JSON + WWR RSS
│   ├── filters.py       # Keyword matching, location checks, scoring
│   ├── storage.py       # Deduplication + CSV/JSON export
│   └── main.py          # CLI entry point
└── tests/
    └── test_filters.py  # Unit tests for filtering & deduplication
