
# Testing Strategy

The automated test suite verifies both correctness and robustness.

## Coverage
- Empty structures (e.g., empty hash map lookups)
- Null/zero values
- Sorting correctness (merge sort)
- Queue behaviour (FIFO)
- Basic server operations (send/process/retrieve)
- Scalability test with ~500 users and many messages

## Run tests
```bash
pytest -vv
