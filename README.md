# PrimeKG

A Biorouter extension for PrimeKG.

Download the PrimeKG precision medicine knowledge graph once from Harvard Dataverse and query it on this computer: node lookup, neighbours and short paths between drugs, diseases, genes and phenotypes. No key needed.

Current version: **0.2.2**

PrimeKG is not on GitHub: the 0.1.0 adapter pointed at a `kg.csv` that does not exist there. This release downloads PrimeKG 2.1 once from Harvard Dataverse (`nodes.csv` and `edges.csv`, about 395 MB, each checked against a pinned size, MD5 and SHA-256), builds a local SQLite index, and answers `primekg_find_nodes`, `primekg_neighbours` and `primekg_paths` from it with no network call. `primekg_download` is the one tool that reaches the network outside the kit, and Biorouter asks before it runs.

This is a Biorouter extension (a `.brxt` bundle) built on the BRXT adapter kit
1.0.1. Install it from BAAM in Biorouter, or from a file:

```bash
biorouter extension install dist/primekgagent.brxt
```

Releases are published at https://github.com/BaranziniLab/biorouter-primekg/releases.

## Tools

- `primekg_status`: shows which targets are configured, their routes and which settings are present. It never shows a value and makes no network call.
- `primekg_get`: reads from a target. It sends `GET`, or `POST` on routes declared as reads, and is marked read only, so Biorouter's Smart approval runs it without asking.

## Targets

| Target | Base URL | Credential | Reads | Writes |
| --- | --- | --- | --- | --- |
| `dataverse` | `https://dataverse.harvard.edu/api` | none | GET `/datasets/**`, GET `/info/**` | none |

## Settings

| Variable | Required | Secret | Purpose |
| --- | --- | --- | --- |
| `PRIMEKG_DATA_DIR` | no | no | Optional folder for the local PrimeKG copy (about 700 MB). Default: a folder beside Biorouter's data, kept across updates. |
| `PRIMEKG_LOG_LEVEL` | no | no | Logging level |

## How it protects your credentials

- Each credential is attached only to requests for its own target's host. A full URL
  that names another host, a path starting with `//`, plain `http` and a redirect to
  another host are all refused, so a prompt that names a URL cannot move a key off
  the service it belongs to.
- Reads use `GET`, or `POST` on the routes declared as reads. Writes go through a
  separate tool that Biorouter asks you to approve every time, and only to declared
  routes.
- The extension never runs a local command. Use Biorouter's Developer shell for that.
- Credential values never appear in tool results, error messages or logs.

## Develop and release

```bash
uv sync
uv run python -m unittest discover -s tests -v   # contract tests and leak suite
uv run python scripts/build_brxt.py               # writes dist/primekgagent.brxt and SHA256SUMS
uv run python scripts/version.py X.Y.Z            # moves every version string together
```

Push a tag `vX.Y.Z` equal to the manifest version to publish a release. The release
workflow refuses any other tag. Do not edit `src/primekgagent/_kit/` or `tests/kit_testing/`:
they are vendored from the kit in the Biorouter repository
(`scripts/brxt-adapter-kit/`, documented in `docs/extensions/brxt-adapter-kit.md`).

## Provenance and credits

Made by the Baranzini Lab (Wanjun Gu, UCSF).

Original work of the Baranzini Lab.

### Sources

| Source | Version | Licence | Credit |
| --- | --- | --- | --- |
| [fastmcp](https://github.com/PrefectHQ/fastmcp) | 4.2.4 | Apache-2.0 | Prefect |
| [httpx](https://github.com/encode/httpx) | 0.28.1 | BSD-3-Clause | Encode OSS Ltd |
| [pydantic](https://github.com/pydantic/pydantic) | 2.13.4 | MIT | Pydantic Services Inc. and individual contributors |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | 2.3.0 | MIT | Anthropic, PBC |

### Data and service credits

- [PrimeKG 2.1](https://doi.org/10.7910/DVN/IXA7BM) is credited to Payal Chandak, Kexin Huang and Marinka Zitnik. Harvard Dataverse lists its data licence as [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Cite Payal Chandak, *PrimeKG*, Harvard Dataverse, V2 (2022), [doi:10.7910/DVN/IXA7BM](https://doi.org/10.7910/DVN/IXA7BM), and Chandak, Huang and Zitnik, *Building a knowledge graph to enable precision medicine*, Scientific Data 10, 67 (2023), [doi:10.1038/s41597-023-01960-3](https://doi.org/10.1038/s41597-023-01960-3).
- [Harvard Dataverse](https://dataverse.harvard.edu/) is credited separately for its service. Its [General Terms of Use](https://dataverse.harvard.edu/api/info/applicationTermsOfUse) refer to separate API terms. The [Dataverse Community Norms](https://dataverse.org/best-practices/dataverse-community-norms) request the data citation and ask third-party API applications to post both sets of terms and disclose lack of affiliation. The full API terms were unavailable during the November 27, 2026 review.

Curated and organized by Wanjun Gu, Baranzini Lab, UCSF.

## License

Apache-2.0. See `LICENSE` and `NOTICE`.
