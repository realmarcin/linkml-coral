# Databases, queries and CDM conversion

Moved from the root `CLAUDE.md`, which points here. It covers the ENIGMA TSV linkml-store database, converting the schema to CDM table definitions, and the KBase CDM parquet linkml-store database with its natural-language and schema-aware queries. Paths in code spans are relative to the repository root.

## LinkML-Store Database for Querying

**Load ENIGMA data into queryable database:**
```bash
# Load all TSV files into linkml-store (DuckDB backend)
just load-store

# Load from custom directory
just load-store /path/to/tsv/files enigma.db

# Or run directly
uv run python scripts/load_tsv_to_store.py ../ENIGMA_ASV_export --db enigma_data.db --create-indexes
```

**Query the database:**
```bash
# Answer the key question: unused "good" reads not used in assemblies
just query-unused-reads 50000  # Reads with >=50K raw reads

# Show database statistics
just query-stats

# Trace provenance lineage for an assembly
just query-lineage Assembly Assembly0000001

# Find entities by criteria
just query-find Reads enigma_data.db --query read_count_category=high --limit 20

# Direct CLI usage
uv run python scripts/enigma_query.py --help
```

**Key queries available:**
- `unused-reads`: Find "good" reads (high read count) NOT used in assemblies
- `stats`: Database-wide statistics and utilization metrics
- `lineage`: Trace complete provenance chain for any entity
- `find`: Generic search across any collection

**Database structure:**
- Backend: DuckDB (columnar, efficient for analytics)
- Collections: Reads (19K), Assembly (3K), Process (130K), Sample, Location, etc.
- Computed fields: read_count_category, provenance parsing, etc.
- 281,813 total records across 10 collections

**Provenance Tracking:**
- Every query execution is automatically tracked
- Complete metadata: user, system, database state, parameters, results
- Execution history: `uv run python scripts/query_provenance_tracker.py --list`
- Reproducibility: Database checksums, environment snapshots, parameter recording

**Documentation:**
- [docs/QUERY_REFERENCE.md](../QUERY_REFERENCE.md) - Quick reference for all query commands
- [docs/DEPLOYMENT_PROVENANCE.md](../DEPLOYMENT_PROVENANCE.md) - Deployment & provenance tracking guide
- [docs/LINKML_STORE_USAGE.md](../LINKML_STORE_USAGE.md) - Comprehensive database usage guide
- All queries support JSON export for standardized output
- All queries automatically create provenance records in `query_provenance/`

## CDM Table Naming Conventions

**Convert LinkML schema to CDM table definitions:**
```bash
# Generate CDM schema with naming conventions
uv run python scripts/linkml_to_cdm.py src/linkml_coral/schema/linkml_coral.yaml \
  --typedef data/typedef.json \
  --json-output cdm_schema.json \
  --report-output cdm_report.txt

# Check for schema issues only
uv run python scripts/linkml_to_cdm.py src/linkml_coral/schema/linkml_coral.yaml --check-only
```

**CDM Naming Rules:**
- Tables: `sdt_<snake_case_name>` (e.g., `Location` → `sdt_location`)
- Primary keys: `<table>_id` (e.g., `sample_id`)
- Foreign keys: `<referenced_table>_id` or `_ids` for arrays
- All columns: lowercase snake_case with underscores only
- Preferred names: If typedef.json defines `preferred_name`, use it (e.g., `OTU` → `ASV` → `sdt_asv`)

**Outputs:**
- `cdm_schema.json` - Machine-readable JSON schema with full metadata
- `cdm_report.txt` - Human-readable report with table/column details
- No changes required to LinkML schema

**Documentation:**
- [docs/CDM_NAMING_CONVENTIONS.md](../CDM_NAMING_CONVENTIONS.md) - Complete specification
- [docs/CDM_CONVERSION_SUMMARY.md](../CDM_CONVERSION_SUMMARY.md) - Summary and examples
- [scripts/linkml_to_cdm.py](../../scripts/linkml_to_cdm.py) - Conversion tool source code

## CDM Parquet → linkml-store Database

**Load KBase CDM parquet data into queryable linkml-store database:**

```bash
# Load core CDM tables (static entities + system tables, 515K rows)
just load-cdm-store

# Load with custom paths
just load-cdm-store data/enigma_coral.db output.db

# Load ALL brick tables - OPTIMIZED FOR 64GB RAM (RECOMMENDED)
just load-cdm-store-bricks-64gb

# Load including dynamic brick tables (sampled at 10K rows each)
just load-cdm-store-full
```

**Memory Requirements:**
- **64GB RAM**: Use `load-cdm-store-bricks-64gb` (automatic chunking, no sampling)
- **128GB+ RAM**: Can use `load-cdm-store-bricks-full` (faster, less chunking)
- **32GB RAM**: Use sampling with `load-cdm-store-full` or sample fewer bricks

**Query the CDM store database:**

```bash
# Show database statistics
just cdm-store-stats

# Find samples from a location
just cdm-find-samples Location0000001

# Search ontology terms
just cdm-search-oterm "soil"

# Trace provenance lineage
just cdm-lineage Assembly Assembly0000001

# Or use Python script directly
uv run python scripts/cdm_analysis/query_cdm_store.py --help
```

**Natural Language SQL Queries (AI-Powered):**

Query the database using plain English questions. Claude API translates your questions to SQL and executes them.

**Using the Skill (Recommended):**
```bash
# Invoke the skill directly
/nl-sql-query

# Or just ask Claude
"Query the database: How many samples are there?"
"Use natural language to find samples with depth > 100"
```

**Using Just Commands:**
```bash
# Basic natural language queries
just cdm-nl-query "How many samples are there?"
just cdm-nl-query "Show me the top 10 locations by sample count"
just cdm-nl-query "Find samples with depth greater than 100"

# JSON output for programmatic use
just cdm-nl-query-json "Count assemblies by type"

# Verbose output to see generated SQL
just cdm-nl-query-verbose "List all reads with read_count over 50000"

# Direct Python usage
uv run python scripts/cdm_analysis/nl_sql_query.py --db cdm_store.db "your question here"
```

**Requirements:**
- Set `ANTHROPIC_API_KEY` environment variable with your API key
- Or pass `--api-key YOUR_KEY` to the script

**Example Queries:**
- "How many samples are in the database?"
- "Show me reads with more than 100,000 read count"
- "Find assemblies with their corresponding samples"
- "What are the most common sample materials?"
- "List locations with the most samples"

**Claude Code Skills:**
- `/nl-sql-query` - Fast natural language queries (basic SQL translation)
- `/schema-query` - Schema-aware queries using LinkML data model (recommended for complex queries)

See `skills/README.md` for installation and usage details.

**Schema-Aware Queries (Using LinkML Schema):**

Query with full understanding of the data model, relationships, and semantics:

```bash
# Using the skill
/schema-query

# Using just commands
just cdm-schema-query "Find samples with their location information"
just cdm-schema-query "Show assemblies with their read data"
just cdm-schema-query "Trace sample → reads → assembly pipeline"

# Explore the schema
just cdm-schema-info              # Show all classes and relationships
just cdm-schema-explore Sample    # Explore Sample class in detail
just cdm-schema-suggest           # Get query suggestions

# JSON output
just cdm-schema-query-json "Find samples from Location0000001"
```

**Advantages of Schema-Aware Queries:**
- Understands relationships defined in LinkML schema
- Knows class descriptions and purposes
- Recognizes required vs optional fields
- Leverages semantic annotations (ontology terms)
- Auto-generates proper JOINs based on data model
- Provides query suggestions based on schema structure

**CDM Database Structure:**
- **44 parquet tables** from KBase CDM (157 MB total)
- **Static entities (sdt_*)**: Location, Sample, Reads, Assembly, Genome, Gene, etc. (17 tables, 273K rows)
- **System tables (sys_*)**: Ontology terms, Type definitions, Process records (6 tables, 242K rows)
- **Dynamic tables (ddt_*)**: Measurement arrays in brick tables (21 tables, 82.6M rows - optionally sampled)

**Key Features:**
- Fast DuckDB-based columnar storage (~50 MB database for core tables)
- Schema validation against CDM LinkML schema
- Computed fields (read_count_category, contig_count_category)
- Parsed provenance arrays (input/output entity types and IDs)
- Efficient querying and analysis

**Documentation:**
- [docs/CDM_PARQUET_STORE_GUIDE.md](../CDM_PARQUET_STORE_GUIDE.md) - Complete loading and querying guide
- [docs/CDM_PARQUET_VALIDATION_GUIDE.md](../CDM_PARQUET_VALIDATION_GUIDE.md) - Parquet validation guide
- [scripts/cdm_analysis/load_cdm_parquet_to_store.py](../../scripts/cdm_analysis/load_cdm_parquet_to_store.py) - Loader source code
- [scripts/cdm_analysis/query_cdm_store.py](../../scripts/cdm_analysis/query_cdm_store.py) - Query interface
