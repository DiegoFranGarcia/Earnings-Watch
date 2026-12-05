# The pipeline's final export

What the site is built from since the pipeline was shut down (ADR 21): the last export the
`publish_site` DAG published, copied from S3 unchanged. `manifest.json` lists every file with its
size, sha256 and row count; `scripts/build_site.py --archive archive/final-export` checks each file
against it before the site is built.

Do not edit these files: a changed file no longer matches its manifest, and the build stops.
