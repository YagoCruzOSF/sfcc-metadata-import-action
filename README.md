# SFCC Metadata Import Payload Action

Prepare a metadata zip for `b2c job import` using either:

- **FULL** mode (package entire source folder), or
- **DELTA** mode (package only changed files from git diff)

This action is designed to keep workflow logic simple and reusable across projects.

---

## What it does

1. Validates `source_path`
2. Resolves mode:
   - `AUTO`:
     - `workflow_dispatch` => `FULL`
     - other events => `DELTA`
3. In `DELTA`, compares `base_sha..head_sha` and selects changed files under `source_path`
4. Builds zip preserving folder structure expected by SFCC import
5. Returns outputs to decide whether to run `b2c job import`

---

## Inputs

| Name | Required | Default | Description |
|---|---|---|---|
| `source_path` | Yes | - | Metadata folder to package (repo-relative) |
| `mode` | No | `AUTO` | `AUTO \| FULL \| DELTA` |
| `base_sha` | No | `""` | Optional diff base SHA (DELTA) |
| `head_sha` | No | `""` | Optional diff head SHA (DELTA) |
| `output_zip` | No | `metadata.zip` | Output zip path (repo-relative) |

---

## Outputs

| Name | Description |
|---|---|
| `skipped` | `true` when there is nothing to import |
| `changed_count` | Number of files included in zip |
| `zip_path` | Zip file path (empty when skipped) |

---

## Usage

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0

- name: Prepare metadata zip
  id: meta
  uses: yagocruzosf/sfcc-metadata-import-action@v1
  with:
    source_path: metadata/main_import
    mode: AUTO
    base_sha: ${{ github.event.before }}
    head_sha: ${{ github.sha }}
    output_zip: metadata.zip

- name: Import metadata
  if: steps.meta.outputs.skipped != 'true'
  run: b2c job import "${{ steps.meta.outputs.zip_path }}" --wait --show-log
