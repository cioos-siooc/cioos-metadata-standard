# CIOOS Metadata Standard

The CIOOS metadata standard defines what a CIOOS metadata record contains and how
each field is written in the formats CIOOS uses.

> **Status: draft, before v1.** Progress is tracked in the
> [roadmap](https://github.com/cioos-siooc/cioos-metadata-standard/issues/13); the architecture and its
> rationale are in [#8](https://github.com/cioos-siooc/cioos-metadata-standard/issues/8).

## What this repository will contain

| Part | Purpose |
|---|---|
| **Field registry** | The normative definition. One row per field: meaning, type, cardinality, whether it's required in each profile (dataset, collection), vocabulary, and where it goes in each format (CIOOS YAML key, ISO 19115-3 XPath, DataCite path, CKAN field, metadata entry form field). |
| **CIOOS YAML JSON Schema** | The standard as producers and converters see it. The CIOOS YAML is the input of [`cioos-metadata-conversion`](https://github.com/cioos-siooc/cioos-metadata-conversion) (and of [`metadata-xml`](https://github.com/cioos-siooc/metadata-xml)). |
| **CIOOS ISO 19115-3 profile checks** | The standard as partners and catalogues see it: the ISO XSDs plus CIOOS-specific rules. ISO 19115-3 is the only input to the CIOOS CKAN catalogues. |
| **Documentation** | Generated mapping tables between the formats, and a validator page. |

Controlled vocabularies (EOVs, relation types, NERC vocabularies…) and value-level
crosswalks live in [`cioos-commons`](https://github.com/cioos-siooc/cioos-commons);
the registry refers to them.

## Where it fits

```
            cioos-metadata-standard (this repo, versioned)
            field registry · YAML JSON Schema · ISO profile checks · docs
                     ▲                         ▲
 vocabularies        │ validates               │ validates
 (cioos-commons) ────┤                         │
                     │                         │
 form ─adapter─► CIOOS YAML ──► cioos-metadata-conversion ──► ISO 19115-3 ──► harvester ──► CKAN
                                 (ISO via metadata-xml)         ▲
                                                                └── partner ISO records
                                                 └──► DataCite (DOIs), ERDDAP, ACDD, CFF
```

## Versioning

- Releases follow semantic versioning.
- **v1** describes the CIOOS YAML as it is produced today.
- **v1.x** releases are additive only: new optional fields, with existing records and outputs unchanged.
- Breaking changes are batched into a major version and announced in advance.

## Licence

[CC-BY-4.0](LICENSE).
