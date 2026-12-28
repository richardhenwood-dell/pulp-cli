# Exporting Content

The `pulp export` command manages exports produced by Pulp exporters.
Exporters are managed with `pulp exporter`.

## Create an Exporter

An exporter defines where exports are written (`--path` must be allowed by `ALLOWED_EXPORT_PATHS`
on the server) and which repositories are exported.

```bash
pulp exporter pulp create --name my-exporter --path /tmp/exports/ \
  --repository file:file:my-repo
```

Repositories are given as `[[<plugin>:]<resource_type>:]<name>` or by href, and `--repository`
can be repeated. Use `pulp exporter pulp update` to change the path or repositories.

## Run an Export

```bash
# Full export of the latest version of every repository of the exporter
pulp export pulp run --exporter my-exporter

# Export specific repository versions, split into 1GB chunks
pulp export pulp run --exporter my-exporter \
  --versions file:file:my-repo 1 --chunk-size 1GB

# Incremental export starting from a previous version
pulp export pulp run --exporter my-exporter --full false \
  --start-versions file:file:my-repo 1 --versions file:file:my-repo 2
```

Options of `run`:

* `--exporter`: Name of the exporter to run (required).
* `--full`: Full export (default `true`) or incremental (`false`).
* `--chunk-size`: Split the export into chunks, e.g. `512MB` or `1GB`.
* `--versions`: Repository version to export, as `<repository> <number>`. Repeatable.
* `--start-versions`: Version to start an incremental export from. Repeatable.

Only repository types that support the `pulpexport` capability can be used.

## Inspect and Remove Exports

```bash
pulp export pulp list --exporter my-exporter
pulp export pulp show --href <export_href>
pulp export pulp destroy --href <export_href>
```
