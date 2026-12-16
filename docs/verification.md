# Verification

Run the test suite locally:

```bash
python -m pip install pytest
PYTHONPATH=src python -m pytest -q
```

Expected at this revision: **15 tests passing**.

## What this proves

- Fatal invariants stop a deploy before anything is applied.
- A snapshot is taken before the write and rollback is confirmed by SHA-256.
- An unconfirmed rollback is an explicit error, never a silent success.
- Every outcome is written to a JSONL audit log.

## Known limits

This is a focused library extracted from production patterns, not a complete deployment platform. Before broader use, review path handling in `LocalDirTransport`, `CommandTransport.remove`, empty-file reads, locking/concurrency and fsync/permissions.
