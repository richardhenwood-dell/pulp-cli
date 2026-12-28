# Managing Exporters

The `pulp exporter pulp` commands manage PulpExporters. An exporter defines where exports are written
and which repositories they contain. Exports themselves are created with `pulp export`.

## Create

```bash
pulp exporter pulp create --name my-exporter --path /tmp/exports/ \
  --repository file:file:my-repo --repository rpm:rpm:other-repo
```

* `--name`: Name of the exporter (required).
* `--path`: Path on the server to write exports to (required). It must be permitted by the
  server's `ALLOWED_EXPORT_PATHS` setting.
* `--repository`: Repository to export, as `[[<plugin>:]<resource_type>:]<name>` or an href.
  Repeatable. Only repository types supporting the `pulpexport` capability are accepted.
* `--repository-href`: Repository href. Repeatable.

## Update

```bash
pulp exporter pulp update --name my-exporter --path /tmp/other/ --repository file:file:my-repo
```

Specifying repositories replaces the exporter's existing repository list.

## List, Show and Destroy

```bash
pulp exporter pulp list [--name <name>]
pulp exporter pulp show --name my-exporter
pulp exporter pulp destroy --name my-exporter
```

`show` and `destroy` accept either `--name` or `--href`.
