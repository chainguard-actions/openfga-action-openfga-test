<!-- markdownlint-disable -->

# Hardening Report: openfga--action-openfga-test/v0.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **openfga--action-openfga-test/v0.1.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Composite step uses a mutable tag instead of a 40-char commit SHA: `uses: jaxxstorm/action-install-gh-release@v1.10.0`.

Locations:

- `action.yml:16`

### script-injection (severity: high)

Rule (a): expression interpolated directly into a run: script: `run: fga model test --tests ${{ inputs.store-file-path }}`. Move it into env (e.g. STORE_FILE_PATH) and reference it as "$STORE_FILE_PATH".

Locations:

- `action.yml:22`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.store-file-path }}" appears directly in run: block of step "Run OpenFGA CLI"; move to env: map

Locations:

- `action.yml:23`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, static-inline-injection

**Notes:**

Pinned jaxxstorm/action-install-gh-release to c5ead9a448b4660cf1e7866ee22e4dc56538031a (v1.10.0). Moved inputs.store-file-path into env STORE_FILE_PATH and referenced it quoted as "$STORE_FILE_PATH" in the run step.

