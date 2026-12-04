# Collection, deployment, and embedding

Use the [README](../README.md) for installation and routine checks. Run commands from the repository root with `.venv` active.

## Routine collection

`python -m scripts.update_data` collects the current campus schedule, reuses archived history, validates inputs, and publishes one coherent dataset.

Review the current term and its expiration in [collection.json](../config/collection.json) at semester change. `--term` overrides the current term with one listed in official indexes, and `--start-year` overrides the first archive year.

- `--reuse-current` publishes from the committed schedule and archive offline. All required history must already be saved.
- `--refresh-history` recollects archived terms and requires source access.

The archive covers every listed course. Grades outside the configured range require a reviewed range extension. Grades for courses absent from a collected term stay unresolved. [Data contract](data-contract.md)

## Source requests and cache

Public XML uses verified HTTPS, a 20-second timeout, two retries by default (maximum five), and at least one second between requests. HTTP 401/403, HTTP 202, and `x-amzn-waf-action` challenge or CAPTCHA responses stop collection immediately. Resume ordinary collection when access returns. `Retry-After` above 60 seconds defers the refresh. Unavailable terms and courses require evidence from a successfully parsed parent index. [Course Explorer verification notes](course-explorer-api.md)

Prior-calendar-year XML caches for 30 days; current-year/discovery responses cache for six hours. `--refresh` bypasses raw caches; `--refresh-history` bypasses raw caches and saved normalized candidates during history collection too. Expired or invalid data is never a request-failure fallback. A cache older than an already published source fetch cannot roll that source backward. Cache hits and reused normalized history preserve original source timestamps. `.cache/` is disposable; committed JSON is the durable last successful data store.

## Collection without publication

Use these only when reviewing an isolated candidate. They write outside `public/` and do not change the live manifest:

```sh
python -m scripts.course_explorer_discovery --years 2025 2026
python -m scripts.collect_campus --term 2026-fall --subjects CS ECE
python -m scripts.collect_campus --term 2025-spring \
  --courses "CS 374" "ECE 374" "CS 107" "STAT 107" "IS 107" \
  --output data/snapshots/selected-2025-spring.json
```

Candidates and attempt reports live in ignored `data/snapshots/`. Run `collect_campus` once per term with a distinct output path.

## Import GPA from a saved CSV

Use the saved CSV and its provenance JSON. The provenance supplies the source URL, fetch time, SHA-256, and byte size. Use `cp1252` for the Wade snapshot below or omit `--encoding` for UTF-8.

```sh
python -m scripts.import_gpa path/to/grades.csv --encoding cp1252 --provenance path/to/provenance.json --export --artifacts-dir data/reports/gpa
```

The exporter checks the raw bytes and exports per-source-row grades in the saved archive’s **requested** terms, including confirmed unavailable terms. It validates the normalized GPA input and stops if an existing input differs. Keep `export-report.json` and `processing.jsonl` with the CSV and provenance for replay. Publish reviewed input changes with `python -m scripts.update_data --reuse-current`.

The saved Wade snapshot was fetched at `2026-10-30T21:15:43.172904Z`. Its 11,806,363 bytes have SHA-256 `7e00a38b6c05c3989342a6580f95965f903e753c66687d5b7d3ed0764080f855`. [Wade GPA CSV source](https://raw.githubusercontent.com/wadefagen/datasets/main/gpa/uiuc-gpa-dataset.csv)

## Publication and retention

The history v2 index references one v1 schedule and department-coverage object per collected semester. Historical objects are immutable and reused across refreshes. A cold checkout can reuse the committed archive without XML caches. Complete local backfill candidates under `data/snapshots/archive/` are resumable after validation; partial coverage files are never mistaken for completed semesters.

The publisher validates a complete temporary bundle: schemas, coverage, source timestamps, enrichment joins, exact byte sizes, and SHA-256 hashes. It promotes immutable `objects/<sha256>.json` files, then atomically replaces `integration.json` last. A failure before that switch leaves the previous manifest, referenced data, and collection timestamps intact. Reports are restored if publication fails. Production rejects synthetic inputs.

After a successful changed publication, objects referenced by the new manifest and the immediately preceding manifest are retained; older unreferenced objects are removed. This gives in-flight readers one previous generation and bounds accumulation across refreshes. Identical republishes do not discard the retained generation. A cleanup error is reported without treating a completed publication as a failed refresh. Interrupted writes may leave extra objects until the next changed successful publication. Per-term schedules and coverage files referenced by an archive index are included in retention. Older complete datasets remain recoverable from Git history.

Consumers must resolve all files from one manifest response. Do not guess filenames, mix generations, or edit hashes/timestamps by hand. See the [contract](data-contract.md). For offline Python access, `load_term("public/data", "2023-spring")` from `scripts.integration` reads and validates one semester; `validate_bundle("public/data")` loads all terms.

## GitHub Pages

Select **GitHub Actions** under **Settings → Pages**. Vite uses `/professor-guide/` for assets and data URLs.

The refresh workflow collects and validates data, builds and tests the iframe, and persists changed data and reports before deploying the tested artifact. The deployment check verifies the manifest revision, assets, referenced JSON hashes, and embed test page.

If branch protection rejects a refresh push, the workflow tries to open a data PR, dispatches its checks, and stops before deployment. That fallback requires permission for the bot to create PRs and dispatch Actions.

```sh
gh workflow run pages.yml -f refresh=true
gh run list --workflow pages.yml
python -m scripts.verify_site https://illini-media-company.github.io/professor-guide/ \
  --expected-manifest public/data/integration.json
```

GitHub Actions records launch and refresh checks. [Initial deployment](https://github.com/Illini-Media-Company/professor-guide/actions/runs/38672910528) · [First full refresh](https://github.com/Illini-Media-Company/professor-guide/actions/runs/38672971027) · [Workflow runs](https://github.com/Illini-Media-Company/professor-guide/actions/workflows/pages.yml)

## Restore a publication

Restore the complete data directory and both generated reports from a known-good v2 archive commit, then validate/build and commit normally:

```sh
git log --oneline -- public/data
git restore --source=<known-good-commit> -- public/data docs/current-coverage.md docs/integration-history-coverage.md
npm run validate:data
npm run build
git add public/data docs/current-coverage.md docs/integration-history-coverage.md
git commit -m "data: restore last successful publication"
git push origin main
```

Restore the entire publication with its original timestamps. Older v1 history and preview publications also require their matching code revision.

## Daily Illini iframe handoff

Use this in a DI custom HTML block:

```html
<iframe
  id="professor-guide-widget"
  src="https://illini-media-company.github.io/professor-guide/?embed=1"
  title="Professor Guide — UIUC courses and professors"
  width="100%"
  height="800"
  style="border: 1px solid #d9d9d9; border-radius: 1.5rem; display: block;"
  loading="lazy"
></iframe>
<p>
  <a href="https://illini-media-company.github.io/professor-guide/"
     target="_blank" rel="noopener">Open Professor Guide full page</a>
</p>
```

The frame has its own scrolling, an accessible title, and a full-page alternative. No dynamic resize messages are used. Query/hash navigation works without a history-route fallback.

Run `npm run build`, `npm run preview`, and open **http://localhost:4173/professor-guide/embed-test.html**. The deployed equivalent is **https://illini-media-company.github.io/professor-guide/embed-test.html**. Chromium checks cover 320/375/768px widths, keyboard disclosures/links, overflow, query/hash loading, and 200% CSS shell zoom. CSS zoom does not certify every browser or assistive technology.

Before DI publication, check the snippet in the staging theme for mobile width, keyboard traversal, scrolling, the full-page link, and retention of iframe attributes.

The validator caps each JSON object below 95 MiB and retained public data below 900 MiB, leaving room under GitHub’s file/site limits. Validation and deployed verification follow every nested archive hash, not just the top-level index.

GitHub’s published-site size limit is documented in [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits). The per-object budget stays below GitHub’s [large-file limit](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).
