# Cloud Result: v52-29

- status: **failed**
- finished: 2026-12-30T03:31:52+00:00
- duration: 0.09s
- files: 1

## Files
- `job.py` (11146 bytes)

## Log tail

```

[stderr]
Traceback (most recent call last):
  File "/home/runner/work/cloud-open-15/cloud-open-15/results/v52-29/job.py", line 199, in <module>
    SPEC = {"domain": "scholar_openlibrary", "category": "text", "base": "https://openlibrary.org/search.json?q={q}&limit=100&page={p}", "kind": "json_path", "path": "docs", "regex": {"id": "key", "title": "title", "summary": "first_sentence", "url": "key", "author": "author_name"}, "fields": {}, "queries": ["artificial intelligence", "machine learning", "open source", "climate change", "quantum computing", "biotechnology", "robotics", "cybersecurity", "renewable energy", "medicine"], "pages": 3, "cloud": true, "bot": true, "prefix": "https://openlibrary.org/works/", "opts": {}, "note": ""}
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               ^^^^
NameError: name 'true' is not defined. Did you mean: 'True'?

```