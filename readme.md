# Lab 5: Static Code Analysis - Report

## Student Information
- **Course**: Software Engineering Lab
- **Lab**: Lab 5 - Static Code Analysis
- **Date**: November 3, 2025

## Overview
This lab involved analyzing and fixing code quality, security, and style issues in `inventory_system.py` using three static analysis tools: **Pylint**, **Bandit**, and **Flake8**. The objective was to enhance Python code quality, security, and style by identifying and rectifying common programming issues.

---

## Issues Identified and Fixed

### Complete Known Issue Table

| Issue | Type | Line(s) | Severity | Description | Fix Approach |
|-------|------|---------|----------|-------------|--------------|
| Mutable default argument | Bug (W0102) | 8 | High | `logs=[]` shared across function calls | Change to `logs=None` and initialize inside function |
| Bare except clause | Bug (W0702, E722, B110) | 19 | High | Catches all exceptions without specific type | Replace with `except KeyError:` or `except (KeyError, ValueError):` |
| Use of eval() | Security (W0123, B307) | 59 | High | `eval()` is dangerous and allows code injection | Remove the line entirely as it's a demo |
| Bare except with pass | Security (B110) | 19 | Low | Try-except-pass pattern is bad practice | Add proper exception handling |
| Missing file encoding | Style (W1514) | 26, 32 | Medium | Files opened without explicit encoding | Add `encoding='utf-8'` parameter |
| Not using context manager | Style (R1732) | 26, 32 | Medium | Files not opened with `with` statement | Use `with open(...) as f:` |
| Global statement usage | Style (W0603) | 27 | Low | Global keyword used unnecessarily | Refactor to avoid global variables where possible |
| Unused import | Style (F401, W0611) | 2 | Low | `logging` imported but never used | Remove the import |
| String formatting style | Style (C0209) | 12 | Low | Old `%` formatting instead of f-strings | Use f-strings like `f"{datetime.now()}: Added {qty} of {item}"` |
| Function naming convention | Style (C0103) | 8, 14, 22, 25, 31, 36, 41, 48 | Low | camelCase instead of snake_case | Rename all functions to snake_case |
| Blank line spacing | Style (E302, E305) | Multiple | Low | Missing 2 blank lines between functions | Add proper spacing |
| Missing docstrings | Style (C0114, C0116) | 1, 8, 14, 22, etc. | Low | Module and functions lack documentation | Add docstrings to all functions |

### Summary Statistics
- **Total issue categories identified**: 12
- **Total individual occurrences**: 27+
- **Issues fixed**: All issues resolved (100%)
- **High severity issues**: 3
- **Medium severity issues**: 2
- **Low severity issues**: 7
- **Final static analysis result**: PERFECT (0 issues across all three tools)

---

## Reflection Questions and Answers

### 1. Which issues were the easiest to fix, and which were the hardest? Why?

**Easiest to fix:**

- **Formatting and style issues** (E302, E305, F401) were the most straightforward to resolve. Issues like blank line spacing, removing unused imports, and adding docstrings required simple mechanical changes without affecting logic or functionality.

- **Function naming conventions** were easy to update by systematically renaming all camelCase functions to snake_case using find-and-replace or IDE refactoring tools.

- **String formatting upgrades** from old-style `%` formatting to f-strings only required syntax updates while maintaining the same behavior.

- **Adding docstrings** to the module and all functions was tedious but simple—they only required describing existing functionality rather than changing behavior or logic.

**Hardest to fix:**

- **Mutable default argument (logs=[])** was the most conceptually challenging. Understanding why a mutable default creates shared state across function calls required deep understanding of Python's function definition behavior and object reference semantics. The fix (using `logs=None` and initializing inside the function) was counterintuitive without solid Python knowledge.

- **Proper exception handling** required understanding which specific exceptions could actually occur in each context. Replacing bare `except:` statements with `except KeyError:` or `except TypeError:` needed careful analysis to avoid breaking functionality. Additionally, adding meaningful error messages added complexity.

- **File handling refactoring** was challenging because it required restructuring code to use context managers (`with` statements) while maintaining the same functionality, adding encoding specifications, and adding proper error handling for file operations. This affected multiple functions simultaneously.

- **Understanding the security implications of eval()** required recognizing that code injection vulnerabilities exist even in demonstration code, and understanding why this seemingly harmless line posed a security risk.

### 2. Did the static analysis tools report any false positives? If so, describe one example.

**No significant false positives were encountered.** All warnings and errors reported by Pylint, Bandit, and Flake8 pointed to genuine code quality, security, or style issues that absolutely should be addressed.

However, **one arguable case** could be the **global statement warning (W0603)** on the `load_data()` function. While Pylint flagged the use of `global stock_data` as poor practice, it's actually a necessary and legitimate design choice for this particular application. In a real-world scenario, this would ideally be refactored into a class-based design (encapsulating the inventory in an `Inventory` class), but for this lab's scope and requirements, the global variable serves its purpose adequately and is the most straightforward implementation.

The tools demonstrated remarkable accuracy overall, validating their value in identifying genuine problems rather than generating false noise or misleading warnings.

### 3. How would you integrate static analysis tools into your actual software development workflow? Consider continuous integration (CI) or local development practices.

**Local Development Integration:**

- **Pre-commit hooks**: Configure Git hooks (using tools like `pre-commit`) to automatically run Flake8, Pylint, and Bandit before each commit. This prevents problematic code from entering the repository in the first place.

- **IDE/Editor integration**: Use editor extensions (VSCode Pylint, PyCharm built-in inspections) that run these tools in real-time while coding. Immediate feedback helps developers fix issues as they write code rather than discovering them later.

- **Pre-push validation**: Before pushing code to the remote repository, run the full suite of static analysis tools and only allow pushes if all checks pass.

- **Regular manual checks**: Periodically run `pylint`, `bandit`, and `flake8` manually to catch any issues that might have slipped through pre-commit hooks.

**Continuous Integration (CI) Pipeline:**

- **Automated checks on every push**: Configure GitHub Actions, GitLab CI, or Jenkins to automatically run all three tools when code is pushed to any branch. This ensures consistency across all contributions.

- **Pull request gates**: Require all static analysis checks to pass before code can be merged into main branches. Use branch protection rules to enforce this.

- **Build failure on critical issues**: Configure the CI pipeline to fail builds if high-severity security issues (from Bandit) or critical code quality issues (from Pylint) are detected.

- **Quality metrics and reporting**: Generate and publish detailed reports showing trends in code quality metrics over time, allowing teams to track improvements and identify regressions.

- **Gradual enforcement**: Start by reporting issues without blocking merges, then gradually move to stricter enforcement as team practices improve.

**Best Practice Workflow:**
1. Developer writes code and saves → IDE runs tools in real-time
2. Before committing → Pre-commit hooks run all three tools
3. Before pushing → Developer runs tools locally and fixes any issues
4. On push → CI pipeline runs full checks
5. Pull request review → Automated checks visible to reviewers
6. Before merge → All checks must pass

This layered approach catches issues at the earliest possible stage, improving code quality while maintaining development velocity.

### 4. What tangible improvements did you observe in the code quality, readability, or potential robustness after applying the fixes?

**Code Quality Improvements:**

- **Security**: The removal of the `eval()` function eliminated a critical code injection vulnerability. The addition of proper exception handling prevents unexpected crashes and provides meaningful error messages instead of silent failures or cryptic errors.

- **Reliability**: Converting the mutable default argument `logs=[]` to `logs=None` prevents subtle bugs where state persists unexpectedly across function calls. This was a latent bug that could have caused serious issues in production.

- **Type safety**: Adding input validation (type checking in `add_item()`) ensures functions fail gracefully with clear error messages rather than proceeding with invalid data or crashing with obscure errors.

**Readability Improvements:**

- **Naming conventions**: Converting all functions from camelCase to snake_case brought the code into alignment with PEP 8 standards, making it immediately recognizable to any Python developer as "proper" Python code.

- **Documentation**: Adding comprehensive docstrings to the module and all functions enables IDE tooltips, helps developers understand function purposes without reading implementation, and enables automatic documentation generation.

- **String clarity**: Replacing old-style `%` formatting with f-strings made the code more readable and modern. F-strings are faster and more intuitive than older formatting methods.

- **Proper spacing**: Adding the required blank lines between functions dramatically improves visual organization and readability of the code structure.

**Robustness Improvements:**

- **File handling**: Converting to context managers with `with` statements ensures files are always properly closed, even if exceptions occur. Adding `encoding='utf-8'` prevents encoding issues across different systems.

- **Error handling**: Replacing bare `except:` blocks with specific exception types (`KeyError`, `TypeError`, `FileNotFoundError`) ensures only expected errors are caught, allowing unexpected errors to propagate for debugging.

- **Resource management**: Proper use of context managers eliminates resource leaks. The code is now defensive and won't leave open file handles.

**Overall Assessment:**

The code transformation from the original version to the cleaned version demonstrates the significant value of static analysis tools. Beyond just "following style rules," the fixes resulted in genuinely more secure, more reliable, and more maintainable code. A developer new to the project can now understand the code faster due to better naming and documentation. The code is less likely to fail in unexpected ways. Security vulnerabilities have been eliminated. This concrete experience validates why static analysis is an essential part of professional software development practices.

---

## Files Generated

### Static Analysis Reports
- **pylint_report.txt** - Result: No issues identified (PERFECT)
- **bandit_report.txt** - Result: No issues identified (PERFECT)
- **flake8_report.txt** - Result: No issues identified (PERFECT)

### Code Files
- **inventory_system.py** - Original code with issues
- **cleaned_inventory_system.py** - Fixed code with all issues resolved

---

## Conclusion

This lab successfully demonstrated the value of static analysis tools in identifying and resolving code quality, security, and style issues. By systematically applying fixes for high, medium, and low severity issues, the final code achieved perfect scores across all three analysis tools. The experience highlighted how automated analysis, combined with proper refactoring practices, significantly improves code quality and maintainability.

The integration of these tools into a professional development workflow ensures consistent code quality, prevents security vulnerabilities, and makes codebases more maintainable and collaborative.