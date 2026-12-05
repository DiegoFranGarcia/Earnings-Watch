# 21. Shut the pipeline down, and keep the site on its final export

## Context

The pipeline ran every business-day morning from 2026-11-19 to 2026-12-05. Then the Snowflake trial
ended, and the project's owner chose to pay for neither Snowflake nor AWS. The site was built from
the export each run published to S3 (ADR 17): with S3 gone, the live Pages deployment would keep
serving, but nothing could rebuild it, not even to say that the pipeline had stopped.

## Decision

- The final export is kept in the repository, in `archive/final-export`: the run's `manifest.json`
  and every file it lists (the seven tables and the dbt docs), exactly as the pipeline published
  them. Every file is within the export's budget of 20 MB per file, which the export enforced.
- The site is built from it with `scripts/build_site.py --archive`, which reads the same manifest
  and makes the same checks as a build from S3: each file's size and sha256, the layout, every
  required table. A file that does not match stops the build, and the site stays as it was.
- `site.yml` needs no credentials: no AWS role, no daily schedule. It builds on a push that
  changes the site or the kept export, or by hand.
- The Pipeline page keeps the whole record and says when it stopped (`RETIRED_ON` in
  `site/src/lib/pipeline.js`): the same page, in the past tense.
- The AWS and Snowflake resources are destroyed with Terraform (the state bucket by hand), and the
  repository is archived: read-only, with its Pages site still served.

## Consequences

- The site's numbers no longer change: they are the pipeline's last export, and the site says so.
- Nothing runs and nothing costs anything; the site depends only on GitHub Pages.
- The lake is gone. Everything in it came from the SEC's public files, and the code that built it
  is here: running the pipeline again means `terraform apply` and a backfill, as on the first day.
