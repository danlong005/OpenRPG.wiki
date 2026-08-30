# Testing

```bash
# Run all tests (validates runtime output)
make test

# Regenerate expected output baselines
make update-expected
```

The test suite includes 115 tests covering language features, built-in functions, error handling, embedded SQL, and record-level access. SQL and RLA tests use SQLite databases that are automatically created and cleaned up during testing.
