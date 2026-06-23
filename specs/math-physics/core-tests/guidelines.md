# test guidelines

This file documents testing guidelines.

# test-file location
Place your test files under `tests/` directory. Create subdirectories for different test categories/targets inside `tests/` to organize your test files.

**Read `tests/index.md` for test structure**


# What to test
The tests should focus on testing the **core functionality** of the project as a software project
- syntax
- type checking
- error-handling
- unit tests
- integration tests
- regression tests

The tests should be designed to be **automated** and run frequently to catch issues early in the development process.

# guidelines

- **Unit tests** for all functions and methods: each function or method fulfulls a specific purpose and should have a corresponding unit test that checks its behavior in isolation
- **Strict input-output type checks**: make sure inputs and outputs have the expected types, and raise errors **with clear message** if not
