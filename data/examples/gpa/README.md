# Synthetic GPA importer fixtures

`tiny-synthetic.csv` exercises Wade’s GPA CSV format. `windows1252-synthetic.csv` includes an accented name to test explicit Windows-1252 decoding.

```sh
python -m scripts.import_gpa data/examples/gpa/tiny-synthetic.csv --synthetic --summary
python -m scripts.import_gpa data/examples/gpa/windows1252-synthetic.csv --synthetic --encoding cp1252 --summary
```

Both commands print a validation summary for a `development_fixture`. Drop `--summary` to inspect the original cells, row-level outcomes, and normalized records. Production export uses the saved CSV and its provenance. [GPA import runbook](../../../docs/operations.md#import-gpa-from-a-saved-csv)
