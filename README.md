# Folklore Clinical Variant Interpretation MCP

One hosted MCP server for public scientific queries and authenticated case workflows.

Endpoint: https://api.helena.bio/folklore/v1/mcp

Version 2.0.0

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23991190.svg)](https://doi.org/10.5281/zenodo.23991190)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/helena-bioinformatics/folklore-mcp/badge)](https://scorecard.dev/viewer/?uri=github.com/helena-bioinformatics/folklore-mcp)
[![AllMCPs Verified](https://allmcps.com/api/badge/folklore-clinical-variant-interpretation-mcp)](https://allmcps.com/mcp/folklore-clinical-variant-interpretation-mcp?verify=930d811d-1fd8-4117-8280-1c6eac1a2ca3)

Connect your MCP client directly to this Streamable HTTP endpoint. No local
Folklore server is required. Anonymous callers receive 11 public tools.
Send your Folklore API key in the Authorization Bearer header to access 18
additional case, source and result tools at the same endpoint. Invalid supplied
credentials fail authentication; they do not select the anonymous catalog.

Create a key in your Folklore account for the selected account and sources.
Keep it in your client's secret store, never in prompts, tool arguments or URLs.
The selected account's native subscription capabilities, usage limits and
eligible credits govern processing. A key does not grant funded compute.

See [case workflows](docs/CASE_WORKFLOWS.md), the
[18 authenticated tool schemas](registry/authenticated-tools.json) and the
[public task recipes](registry/task-contracts.json).

## Classify a variant

Connect your MCP client to:

```text
https://api.helena.bio/folklore/v1/mcp
```

Access is anonymous. Call `classify_germline_variant`:

```json
{"name":"classify_germline_variant","arguments":{"assembly":"GRCh38","query":"NM_007294.4:c.68_69del"}}
```

Input: one public GRCh38 nuclear germline SNV or simple indel smaller than 50 bp.
Accepted notation includes supported HGVS, SPDI, rsID and genomic coordinates.
Preserve transcript versions and reference alleles.

A resolved identity with successful interpretation includes automated ACMG/AMP
classification, reported criteria, annotations, source evidence and provenance.
Submitted ClinVar assertions retain their own source attribution alongside the
Folklore classification. A VUS is a classification outcome.

| Status | Next step |
| --- | --- |
| `resolved` | Read interpretation status, then classification and evidence. |
| `ambiguous` | Present candidates for an explicit allele choice. |
| `not_found` | Report the source-scoped miss. |
| `invalid_request` | Supply a corrected supported expression. |
| `unsupported` | Select a workflow for the requested variant type or assembly. |
| `resolution_unavailable` | Inspect the typed error and retry policy. |

Interpretation status is `success` or `unavailable`. Transport, JSON-RPC, MCP
and adapter errors have separate fields. See [typed outcomes](docs/TYPED_OUTCOMES.md).

## Scientific tools

| Tool | Operation |
| --- | --- |
| `classify_germline_variant` | Resolve, classify and assess one supported germline variant. |
| `search_variant_literature` | Retrieve publications linked to a resolved variant. |
| `get_publication_details` | Retrieve the bibliographic record and abstract for a PMID. |
| `search_literature_corpus` | Search publications by scientific question or public identifier. |
| `get_gene_disease_associations` | Retrieve ClinGen assertions for an exact gene symbol or HGNC identifier. |
| `search_disease_genes` | Retrieve ClinGen assertions by MONDO identifier or disease-name substring. |
| `resolve_gene` | Resolve a human gene symbol, alias or stable identifier. |
| `get_gene_profile` | Read the selected HGNC gene at its returned snapshot. |
| `get_gene_section` | Continue one profile section using its cursor. |
| `search_gene_literature` | Retrieve a separate live publication capture for the selected gene. |

ClinGen results preserve assertion-level disease identity, inheritance, validity
assessment, panel, date and source links. Profile sections retain provider,
assembly, release, units and pagination. Gene literature has its own capture
identity. Follow [gene-disease](docs/GENE_DISEASE_EVIDENCE.md) and
[gene-profile](docs/PUBLIC_GENE_PROFILES.md) contracts for exact inputs.

`support_helena` provides links to the separate Helena Good service when the
user asks about supporting Helena. An optional MCP App renders variant results.

## Connect an agent or application

The hosted server uses stateless Streamable HTTP and MCP `2026-07-28`.
Requests carry matching protocol metadata and routing headers. Supported methods
include `server/discover`, `tools/list`, `tools/call`, `prompts/list`,
`prompts/get`, `resources/list` and `resources/read`.

- [Direct Streamable HTTP](integrations/direct-streamable-http/README.md)
- [OpenAI Agents SDK](integrations/openai-agents-python/README.md)
- [Biomni](integrations/biomni/README.md)
- [Biorouter](integrations/biorouter/README.md)
- [Dify](integrations/dify/README.md), [n8n](integrations/n8n/README.md),
  [Galaxy](integrations/galaxy/README.md), [KNIME](integrations/knime/README.md)
- [Notebook workflow](integrations/notebooks/README.md)

The [compatibility guide](docs/COMPATIBILITY.md) records protocol/client
observations. All clients sharing egress use the [same rate budget](docs/RATE_LIMITS.md).

## Agent Skill and workflow prompts

Install the [portable Agent Skill](skills/folklore-clinical-variant-interpretation/SKILL.md)
using the [installation guide](docs/AGENT_SKILL.md). It routes pathogenicity,
VUS, ClinVar, population-frequency, gene-disease and literature tasks to the
hosted tools. The skill source includes OpenAI interface metadata.

[Workflow prompts](docs/WORKFLOW_PROMPTS.md) compose tool operations for
classification, VUS assessment, ACMG/AMP explanation, identity verification and
variant-literature comparison. Each accepts one public variant expression.

## Run the adapter

The Apache-2.0 adapter implements MCP transport, public API clients and validated
response projection. Folklore's scientific authorities produce normalization,
annotation, evidence aggregation and classification.

```bash
python3.12 -m venv .venv
. .venv/bin/activate
pip install -e '.[dev]'
FOLKLORE_MCP_ENABLED=true \
FOLKLORE_LITERATURE_ENABLED=true \
FOLKLORE_GENE_DISEASE_ENABLED=true \
FOLKLORE_PUBLIC_GENE_ENABLED=true \
folklore-mcp
```

Capabilities are enabled through the flags above. Gene literature requires both
public-gene and literature capabilities. The default upstream is
`https://api.helena.bio`; local contract tests support `localhost` and
`127.0.0.1`. The standalone HTTP image uses `Dockerfile.adapter`; `Dockerfile`
provides the pinned stdio bridge.

## Verify and measure

```bash
pytest
ruff check .
ruff format --check .
python3 ops/reconcile_discovery.py
```

The read-only reconciler compares runtime, Server Card and Official Registry
state, with separate aggregator observations. `python3 ops/public_smoke.py`
checks discovery, prompts and resources.

Public measurement sources:
[variant interpretation](benchmarks/variant-interpretation/README.md),
[100-case agent discovery](benchmarks/agent-discovery/README.md),
[60-query search discovery](benchmarks/search-discovery/README.md) and
[genomic discovery cohort](benchmarks/genomic-discovery/v1/README.md).

## Registry and citation

- Registry name: `io.github.helena-bioinformatics/folklore`
- Publisher: Helena Bioinformatics
- Website: <https://folklore.helena.bio>
- [Task routing metadata](registry/agent-selection.json)
- [Per-tool task contracts](registry/task-contracts.json)
- [Security reporting](SECURITY.md)
- [Source boundary](docs/PUBLIC_SOURCE_BOUNDARY.md)
- [Citation metadata](CITATION.cff)

The immutable MCP adapter 1.6.0 archive is
[10.5281/zenodo.23817704](https://doi.org/10.5281/zenodo.23817704), from signed tag
`folklore-mcp-v1.6.0` at `55a332c6dd6bd4650e921c12ac145b8e0f90476a`.
The Biorouter-tag archive is
[10.5281/zenodo.23818207](https://doi.org/10.5281/zenodo.23818207).

## Provenance and credits

Adapted from Folklore MCP by Helena Bioinformatics (Apache-2.0).

The Baranzini Lab, University of California, San Francisco, rebuilt the Biorouter bridge for this fork.

### Sources

| Source | Version or commit | Licence | Credit and people | Use and what |
| --- | --- | --- | --- | --- |
| [Folklore MCP](https://github.com/helena-bioinformatics/folklore-mcp) | version 2.0.0 | Apache-2.0 | Helena Bioinformatics; people: Vladimir Mitev | bundled with changes: the Biorouter bridge (integrations/biorouter: its server, skill, manifest and locked dependencies) with the repository's LICENSE and NOTICE, rebuilt from upstream commit 37d425f8 at 8a70b160 in the fork Broccolito/folklore-mcp; the hosted service it forwards calls to is listed under data and services |
| [FastMCP](https://github.com/PrefectHQ/fastmcp) | version 3.4.10 | Apache-2.0 | Jeremiah Lowin and Prefect | installed as a dependency: Python dependency: the MCP framework the bridge serves the hosted tools with |
| [HTTPX](https://github.com/encode/httpx) | version 0.28.1 | BSD-3-Clause | Encode OSS Ltd | installed as a dependency: Python dependency: the HTTP client of the bridge's connection to the hosted service; FastMCP installs it |

Changes for Biorouter: Helena Bioinformatics wrote the adapter and its Biorouter bridge; the Baranzini Lab rebuilt the bridge from upstream commit 37d425f8 at 8a70b160 in the fork Broccolito/folklore-mcp: it restored the public-input and professional-review instructions in the server and its skill, moved FastMCP from 3.4.2 to 3.4.10, made certifi 2026.10.23 and the MCP Python SDK 1.30.0 direct dependencies, updated other locked dependencies with published security fixes (Authlib, dnspython, joserfc, OpenTelemetry API, PyJWT), and set the version to 2.0.0+biorouter.1.

### Data and services

| Data or service | Kind | Provider | Terms | How it is used | Citation |
| --- | --- | --- | --- | --- | --- |
| [Folklore API by Helena Bioinformatics (api.helena.bio)](https://api.helena.bio) | service | Helena Bioinformatics | Helena Bioinformatics states access, not data terms: 11 public tools without a key, 18 more with a key from the person's Folklore account, one shared rate budget (docs/RATE_LIMITS.md), and automated variant classifications that support qualified professional review and are not patient diagnoses or treatment recommendations; no licence is stated for the returned data (Broccolito/folklore-mcp README at folklore-biorouter-v2.0.0+biorouter.1, read 2026-11-27) | read at run time | Helena Bioinformatics. Folklore Clinical Variant Interpretation MCP 2.0.0. doi:10.5281/zenodo.23991190 |
| [The Folklore genetics literature corpus, drawn from PubMed](https://folklore.helena.bio) | dataset | Helena Bioinformatics (drawn from PubMed) | Helena Bioinformatics states no terms for the corpus as a whole (Broccolito/folklore-mcp README at folklore-biorouter-v2.0.0+biorouter.1, read 2026-11-27); the PubMed records it is drawn from keep NLM's terms: NLM public-domain search and metadata service; terms: https://www.ncbi.nlm.nih.gov/books/NBK25501/ (as BioMCP 0.9.3's source inventory records it, reviewed 2026-04-10) | read at run time |  |
| [ClinVar assertions and population frequency evidence, as Folklore reports them](https://folklore.helena.bio) | service | National Center for Biotechnology Information (ClinVar), as Helena Bioinformatics' Folklore API reports it | NCBI public-domain submission archive; terms: https://www.ncbi.nlm.nih.gov/clinvar/docs/maintenance_use/ (as BioMCP 0.9.3's source inventory records it, reviewed 2026-09-27) | read at run time |  |
| [ClinGen Gene-Disease Validity, through the hosted service](https://clinicalgenome.org) | service | Clinical Genome Resource (ClinGen), through Helena Bioinformatics' hosted service | public ClinGen curation resources with publication and attribution expectations; terms: https://clinicalgenome.org/ (as BioMCP 0.9.3's source inventory records it, reviewed 2026-09-27) | read at run time |  |

### Contributors

- Wanjun Gu, Baranzini Lab, UCSF: rebuilt it for Biorouter

The copyright lines and licences of the components above are in `NOTICE`.

Curated and organized by Wanjun Gu, Baranzini Lab, UCSF.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

Automated variant classifications support qualified professional review and are not patient diagnoses or treatment recommendations.
