# Error Handling Workshop

*A workshop in [Modern C++ Best Practices](https://www.uu.se/en/study/course?query=5SD818) at Uppsala University, Campus Gotland.*

This workshop is about **designing and implementing an error handling strategy** for a small but realistic module: loading a game configuration from a file.

The starting code is deliberately messy. Your job is to:

1. Classify the different kinds of failures.
2. Choose one of the two supplied interfaces.
3. Refactor the implementation to follow that policy.
4. Update and run the tests for success and failure cases.
5. Handle errors at the application boundary.

The focus is not on the file format itself, but on **how the API signals failures** and how callers respond.

## Set up the workshop

Fork this repository and clone your fork, or download the source ZIP from the **Code** menu and extract it. Open `error-handling-workshop.sln` in Visual Studio 2026 with **Desktop development with C++** and **Test Adapter for Google Test** installed. The solution uses the v145 toolset and `/std:c++latest`.

1. Open **View > Solution Explorer** if the panel is closed. Right-click the top-level **Solution 'error-handling-workshop'** node and choose **Restore NuGet Packages**. Visual Studio downloads the Google Test package specified by the project.
2. Right-click the **tests** project in Solution Explorer and choose **Build**.
3. Open **Test > Test Explorer** and choose **Run All**. Check that the five baseline tests pass before changing any code.

If **Restore NuGet Packages** is missing, open **Tools > NuGet Package Manager > Package Manager Settings**. Under **Package Restore**, enable **Allow NuGet to download missing packages**, then retry. If NuGet cannot find the package, check that **nuget.org** is enabled under **Package Sources**. Its source URL is `https://api.nuget.org/v3/index.json`. [Microsoft's package restore instructions](https://learn.microsoft.com/en-us/nuget/consume-packages/package-restore)

If you downloaded the ZIP, create a local Git repository and commit the original starter after checking that the five baseline tests pass. If you cloned the repository, the starting code is already committed. Make a separate commit for each working refactoring step.

During the refactor, build the **tests** project on its own. It compiles the loader directly, so the old demo call site can wait until Part 5.

---

## File format

The configuration format is intentionally simple:

- First line: `width` (integer)
- Second line: `height` (integer)
- Third line: `title` (string, rest of line)

A dimension line must contain a complete integer. An input such as `720px` is invalid. The title is required and must be nonempty.

Example:

```
1280
720
My Awesome Game
```

### Sample files are in data/:

* config_ok.txt – valid config.
* config_missing_field.txt – a truncated file with only the width line.
* config_invalid_value.txt – values that should be rejected.
* config_malformed.txt – non-numeric where a number is expected.

## Learning goals

By the end of the workshop you should be able to:

* *Distinguish between:*
    * Programming bugs / invariant violations
    * Environmental or user errors (file missing, malformed input)
    * Expected failure as a normal branch (for example: config file not found and we fall back to defaults)
* *Choose appropriate mechanisms:*
    * Assertions / precondition checks
    * Exceptions
    * Optional / expected / error codes for recoverable failures
* Implement the chosen error handling strategy consistently across a small module.
* Write tests that cover both success and failure paths.

---

## Workshop Structure

### **Part 1 – Warm-up (Classification Exercise)**

Spend 15 minutes in pairs or small groups. Consider failures like:

- Config file does not exist.
- Config file exists but contains non-numeric width/height.
- Width or height is zero or negative.
- Title line is missing or empty.
- Internal logic later assumes `width > 0` and `height > 0` and crashes when this is violated.

For each case, decide:

- **Is this:**
    - A programming bug / invariant violation?
    - An environmental or user error?
    - An expected failure that the caller can branch on?

- **Which mechanism would you use:**
    - Assertion / contract check?
    - Exception?
    - Optional / expected / error code?

Be ready to explain your choices.

---

### **Part 2 – Choose an Error API**

Look at `bad_config_loader.hpp` and `bad_config_loader.cpp`.

The current API is:

```cpp
struct Config {
    int width;
    int height;
    std::string title;
};

extern Config g_config;

bool load_config(const std::string& path);
```

#### Problems to notice (non-exhaustive):

* Uses a global g_config.
* Returns only bool, no information about what went wrong.
* Logs errors deep inside the loader.
* Mixes concerns: loading, validation, fallback defaults, logging.

Choose one interface. The header already supplies `ConfigError` and `ConfigLoadException`.

**Option A — expected**

```cpp
std::expected<Config, ConfigError> load_config(const std::string& path);
```

Include `<expected>` in the header. Return a `Config` on success and a `std::unexpected` holding the error code on failure.

**Option B — exceptions**

```cpp
Config load_config(const std::string& path);
```

Return a `Config` on success. For a documented load failure, you can throw the supplied `ConfigLoadException` with the matching error code or define a distinct exception type for each failure category. Provide a useful diagnostic in either case.

Both interfaces use the same failure categories. The table names them using `ConfigError`.

| Input problem | Error code |
|---|---|
| The file cannot be opened | `CannotOpen` |
| A required line is absent, a dimension line is not a valid integer, or the title is empty | `ParseError` |
| A parsed dimension is zero or negative | `InvalidValue` |

Use the warm-up to explain why an invalid dimension from the file is a load failure. The code that uses a successfully loaded `Config` can rely on positive dimensions.

### **Part 3 – Refactor the Loader**

Refactor `bad_config_loader.cpp` so that:

- `g_config` is no longer used.
- The loader:
    - Reads the file.
    - Validates the contents.
    - Signals errors using your chosen API.
- The loader signals failures through the chosen API. The caller owns logging, messages, and fallback decisions.
- Start with a valid file and a file with a negative dimension. Switch to Part 4 as soon as the new declaration is in place, then work through the remaining cases one test at a time.

Separating file I/O from parsing is an optional refactoring once the tests pass.

---

### **Part 4 – Add Tests**

Adapt the baseline Google Test cases in `tests/test.cpp` to your chosen interface. Build the **tests** project and run the test you are working on in **Test Explorer**. Use the existing fixture paths.

| Fixture | What to check |
|---|---|
| `config_ok.txt` | Success and all three config fields |
| `does_not_exist.txt` | `ConfigError::CannotOpen` |
| `config_malformed.txt` | `ConfigError::ParseError` |
| `config_missing_field.txt` (truncated file) | `ConfigError::ParseError` |
| `config_invalid_value.txt` | `ConfigError::InvalidValue` |

With `std::expected`, assert that a failure result has no value before reading `error()`. With the supplied exception class, fail the test if the call returns normally, then catch `const ConfigLoadException&` and check its `code()`. With distinct exception classes, use `EXPECT_THROW` to check the specific type.

Keep both the malformed-file and truncated-file tests. They exercise different inputs even though both report a parse error. Check the error category promised by your API. Check the precise message text separately if its wording is part of the promised behaviour.

Get the valid and invalid-value cases passing first. Then work through the other failures and run the full suite.

If you have time, add a further test for an interesting input such as a present but empty title, a dimension line containing extra text, or a valid file whose final line ends at EOF.

---

### **Part 5 – Handle Errors at the Boundary**

Update `main()` in `demo/demo.cpp` to call your new API. For this demo, print the loaded settings and exit successfully on success. On failure, print a useful message and return a failure exit status.

Build the whole solution. Run the demo with `data/config_ok.txt` and `data/config_invalid_value.txt` by changing the path passed to the loader. Use the demo to check what the user sees, and the tests to check the loader's result.

---

### **Stretch Ideas (If You Finish Early)**

- Extend `Config` with more fields and adjust your error handling.
- Add a function to save config back to disk and decide how it reports errors.
- Add a thin `ConfigLoader` type that holds the path and has a `reload()` member, and decide how it reports and stores the last error.

## Reading and references

- *A Tour of C++*, third edition, chapter 4 (Error Handling).
- *C++ Core Guidelines Explained*, chapters 9 and 12.
- [Modern C++ Best Practices course syllabus](https://www.uu.se/en/study/syllabus?query=51136).

## Previous edition

The 2025 tag preserves the workshop as it was before the 2026 revision.
