# CLAUDE.md

This file guides Claude Code (claude.ai/code) when working with code in this repository.

## linkml-coral

LinkML schema repository for CORAL, implementing the ENIGMA Common Data Model using the LinkML
(Linked Data Modeling Language) framework. This project converts CORAL typedef JSON definitions
into semantic LinkML schemas with enhanced validation and ontology integration.

## Initial Setup

**First-time setup requires initializing the CORAL submodule:**
```bash
git clone https://github.com/realmarcin/linkml-coral
cd linkml-coral
git submodule update --init --recursive
uv sync
```

The CORAL repository is a git submodule at `CORAL/` containing the source `typedef.json` file.

## Essential Commands

```bash
uv sync                  # Install/sync dependencies
uv run <command>         # Run commands in the virtual environment
just test                # Run all tests (schema, Python, examples)
just gen-project         # Generate project files from schema
just lint                # Lint the schema
uv run ruff check        # Python linting; needs ruff on PATH (not a project dependency)
just site                # Generate project and documentation locally
just testdoc             # Build docs and run test server (http://localhost:8000)
just visualize           # Generate schema ER diagrams
just analyze             # Analyze schema structure and relationships
just validate-tsv <file> # Validate specific TSV file
just clean               # Clean all generated files
just clean-viz           # Clean only visualization outputs
```

Never use `pip` directly - this project uses `uv` for dependency management.

**Common development tasks:**
```bash
# Update CORAL submodule and sync typedef.json:
git submodule update --remote CORAL                # Pull latest CORAL changes
cp CORAL/back_end/python/var/typedef.json data/    # Sync typedef.json to data/

# After modifying schema:
just gen-project    # Regenerate all derived files
just test           # Verify changes don't break anything
```

## Testing Strategy

`just test` runs, in sequence: **schema validation** (ensures schema can be processed),
**Python unit tests** (pytest; functional style preferred) and **example validation** (tests
valid/invalid data against schema). Single test: `uv run pytest tests/test_specific.py::test_name`;
stop on first failure, verbose: `uv run pytest -xvs`.

## Repository Structure

**Core schema files (edit these):**
- `src/linkml_coral/schema/linkml_coral.yaml` - **PRIMARY SCHEMA - THE source of truth for all
  schema modifications**

**Source data from CORAL submodule:**
- `CORAL/back_end/python/var/typedef.json` - Original CORAL typedef JSON (from git submodule)
- `data/typedef.json` - Copy of typedef.json (reference only, sync from submodule when needed)
- `data/coral_enigma_schema.yaml` - CORAL ENIGMA schema as YAML (from typedef.json, reference only)

**Generated files (do not edit; `docs/agents/` is edited by hand):**
- `src/linkml_coral/datamodel/` - Python dataclasses and Pydantic models
- `project/` - Other generated formats (Java, TypeScript, OWL, etc.; `just gen-project`, gitignored)
- `docs/elements/`, `docs/schema/` - Generated documentation (`just gen-doc`, `just site`)
- `docs/CDM_DATA_DICTIONARY.md`, `docs/cdm_data_dictionary.html` - CDM data dictionary
  (`scripts/cdm_analysis/generate_data_dictionary.py`)
- `examples/output/` - Generated example output (written by `just test`, gitignored)

**Test data:**
- `tests/` - Unit tests directory (pytest-based tests in `tests/test_*.py`)
- `tests/data/valid/` - Valid example data (naming: `ClassName-{name}.yaml`, e.g. `Sample-001.yaml`)
- `tests/data/invalid/` - Invalid examples for negative testing (verify validation catches errors)

**Utility scripts (scripts/ directory) and modules (src/linkml_coral/utils/):**
- `analyze_schema.py`, `visualize_schema.py`, `visualize_relationships.py` - Schema analysis tools
- `load_tsv_to_store.py`, `enigma_query.py`, `query_provenance_tracker.py` - Database/query tools
- `linkml_to_cdm.py` - CDM table naming converter
- `generate_enums_from_obo.py` - Auto-generate LinkML enums from OBO microtypes
- `update_schema_with_microtypes.py` - Update schema with semantic types and enums
- `validate_all_exported_tsvs.py`, `generate_html_validation_report.py` - Batch validation, reports
- `test_*.py`, `debug_*.py`, `fix_*.py` - Exploratory/debug scripts (not part of test suite)
- `src/linkml_coral/utils/obo_parser.py` - OBO parser for extracting microtypes and ontology terms

## Architecture Overview

**Key transformations from CORAL typedef JSON to LinkML:**
- Fixes coordinate validation (latitude range corrected from [-180,180] to [-90,90])
- Corrects FK typos (e.g., "Strain.Name" → "Strain.name")
- Adds semantic annotations and ontology prefix management
- Enhances validation with patterns, constraints, and type checking
- Maps CORAL scalar types: "text"→string, "int"→integer, "float"→float, "[text]"→multivalued
- Preserves provenance workflow annotations from typedef process_types/process_inputs

## LinkML Best Practices

- **Naming**: CamelCase for classes, snake_case for slots/attributes
- **Polymorphism**: Use `type` field with `type_designator: true`
- **Documentation**: Include meaningful descriptions for all elements
- **Standards**: Map to existing standards (e.g., dcterms, OBO terms)
- **Ontology terms**: Never guess IDs - use OLS MCP to look up terms

## OBO Microtype Integration

Read [docs/agents/obo-microtypes.md](docs/agents/obo-microtypes.md) when changing the schema's
semantic types, enums or slot microtype annotations (derived from the `ME:` microtypes in CORAL's
`context_measurement_ontology.obo`), when regenerating enums from that file, or when working on
`src/linkml_coral/utils/obo_parser.py`.

## TSV Data Validation

```bash
just validate-quick data/export/exported_tsvs/Sample.tsv         # Quick (linkml-validate only)
just validate-tsv-enhanced data/export/exported_tsvs/Sample.tsv  # Enum + FK + quality metrics
just validate-batch                                              # Batch validate all TSV files
just validate-batch-files data/export/exported_tsvs Sample Reads Assembly  # TSV dir first
just validate-report-html validation_reports/<report>.json       # HTML report from JSON results
```

Main script: `scripts/validate_tsv_linkml.py` (uses linkml-validate). Target data:
`/Users/marcin/Documents/KBase/CDM/ENIGMA/ENIGMA_ASV_export/*.tsv` (outside the repository);
`data/export/exported_tsvs`, the recipes' default TSV directory, is gitignored local data. The
legacy `./validate_*.sh` scripts use basic linkml-validate without enhanced features; use
`just validate-batch` for full validation capabilities. Read
[docs/agents/tsv-validation.md](docs/agents/tsv-validation.md) when running, changing or
interpreting TSV validation: checks, report formats, column-to-slot mapping, legacy scripts.

## Schema Visualization and Analysis

Besides `just visualize` and `just analyze`: `just visualize-overview` (simplified diagrams without
attributes), `just visualize-all` (all formats; requires mermaid-cli) and `just schema-stats`
(quick statistics). Read
[docs/agents/schema-visualization-and-analysis.md](docs/agents/schema-visualization-and-analysis.md)
when running or changing the visualization or analysis scripts, or for their options and outputs.

## Databases and Queries

**ENIGMA TSV data in linkml-store (DuckDB backend):**
```bash
just load-store                              # Load TSV data into database first
just query-unused-reads 50000                # "Good" reads (>=50K raw reads) not used in assemblies
just query-stats                             # Show database statistics
just query-lineage Assembly Assembly0000001  # Trace provenance lineage
just query-find Reads enigma_data.db --query read_count_category=high --limit 20  # db before flags
```

All queries automatically create provenance records in `query_provenance/`.

**KBase CDM parquet data in linkml-store:**
```bash
just load-cdm-store              # Load core CDM tables (static entities + system tables, 515K rows)
just load-cdm-store-bricks-64gb  # Load ALL brick tables - OPTIMIZED FOR 64GB RAM (RECOMMENDED)
just load-cdm-store-full         # Load including dynamic brick tables (sampled at 10K rows each)
just cdm-store-stats             # Show database statistics
```

**Memory Requirements:**
- **64GB RAM**: Use `load-cdm-store-bricks-64gb` (automatic chunking, no sampling)
- **128GB+ RAM**: Can use `load-cdm-store-bricks-full` (faster, less chunking)
- **32GB RAM**: Use sampling with `load-cdm-store-full` or sample fewer bricks

**Natural-language and schema-aware queries** (`just cdm-nl-query`, `just cdm-schema-query`)
call the Claude API: set the `ANTHROPIC_API_KEY` environment variable, or pass
`--api-key YOUR_KEY` to the script. Claude Code skills (installation and usage: `skills/README.md`):
- `/nl-sql-query` - Fast natural language queries (basic SQL translation)
- `/schema-query` - Schema-aware queries using LinkML data model (recommended for complex queries)

**CDM Naming Rules** (applied by `scripts/linkml_to_cdm.py`, the LinkML-to-CDM table converter):
- Tables: `sdt_<snake_case_name>` (e.g., `Location` → `sdt_location`)
- Primary keys: `<table>_id` (e.g., `sample_id`)
- Foreign keys: `<referenced_table>_id` or `_ids` for arrays
- All columns: lowercase snake_case with underscores only
- Preferred names: If typedef.json defines `preferred_name`, use it
  (e.g., `OTU` → `ASV` → `sdt_asv`)

Read [docs/agents/databases-and-cdm.md](docs/agents/databases-and-cdm.md) when loading, querying
or inspecting either database, or when converting the schema to CDM table definitions. Complete
naming specification: [docs/CDM_NAMING_CONVENTIONS.md](docs/CDM_NAMING_CONVENTIONS.md).

## Configuration Files

- `config.yaml` - LinkML generator configuration
- `pyproject.toml` - Python project configuration
- `.editorconfig` - 4 spaces for Python, 2 for YAML/JSON
- `mkdocs.yml` - Documentation site configuration
