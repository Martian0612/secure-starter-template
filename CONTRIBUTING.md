# Contributing to Secure Starter Template

Feedback, bug reports, ideas, and pull requests are all welcome. Whether you are spotting an edge case, suggesting a new security check, or improving the setup for other developers, thank you for contributing to **Secure Starter Template**.

## Collaboration & Feedback
- **Questions & Ideas:** Have a suggestion on how to make this template stronger or easier to use? Open an issue to discuss the approach before or while working on it—early feedback helps avoid wasted effort.
- **Reviews & Iteration:** Pull requests may go through back-and-forth review to balance strong protection with low false positives and clean defaults. Constructive discussion is encouraged.

## Branch Naming
Always create a new branch from `main` instead of committing directly to `main`, and give it a clear, lowercase, hyphen-separated name with a prefix:
- `feat/<short-name>` — new rules, checks, or template capabilities (e.g., `feat/detect-jwt-tokens`, `feat/add-secretlint-check`)
- `fix/<short-name>` — bug fixes or false-positive adjustments (e.g., `fix/gitleaks-placeholder-allowlist`, `fix/ignore-env-local-edge-case`)
- `docs/<short-name>` — documentation and guide updates (e.g., `docs/expand-contributing-guide`)
- `chore/<short-name>` — maintenance, pinning, or workflow housekeeping (e.g., `chore/pin-gitleaks-version`)

## Feature Additions & Security Practices to Explore
As this template evolves, contributions and ideas around the following areas fit its scope well:
- **Broader Secret & Credential Coverage:** Expanding `.gitleaks.toml` rules (with targeted allowlists to limit false positives) for API tokens, private keys, cloud credentials, connection strings, and common config/text formats.
- **Stronger `.gitignore` Coverage:** Adding safe, well-scoped ignore patterns for sensitive local files, keystores, certificates, environment variants, and local databases/logs without hiding legitimate project files.
- **CI Hardening & History Checks:** Improving GitHub Actions workflows so scans are reliable, pinned to verified versions/SHAs, and clear about commit/history coverage.
- **Additional Security Practices & Tooling (Optional / Modular):** Exploring complementary checks where they add real value—such as dependency/lockfile vulnerability auditing, secret-scanning or static-analysis checks, or clear guidance on secret rotation and accidental-leak recovery.
- **Edge-Case Test Fixtures:** Adding reproducible test scenarios (using dummy values only) for tricky cases like `.env` variants, `.txt`/`.json`/`.yaml` files, and multi-commit changes.

## Submitting Changes
1. Fork [secure-starter-template](https://github.com/Martian0612/secure-starter-template) and create a properly named branch from `main`.
2. Keep changes focused on the issue or improvement you are addressing, and avoid adding unrelated files.
3. **Use dummy values only:** Never put real secrets, API keys, or sensitive credentials in issues, PRs, or test cases.
4. Run available local checks (such as `pre-commit` or Gitleaks checks) and verify your changes before opening a pull request.
5. Open a pull request explaining what changed, why it is needed, and any trade-offs or testing notes.
