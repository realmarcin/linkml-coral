# TSV data validation

Moved from the root `CLAUDE.md`, which points here. It covers validating ENIGMA TSV files against the schema: commands, checks, reports, column mapping, workflows and the legacy scripts. Paths in code spans are relative to the repository root.

## TSV Data Validation

The validation system provides comprehensive checking of ENIGMA TSV files against the LinkML schema with **enum validation**, **foreign key validation**, **data quality metrics**, and **multi-format reporting**.

### Quick Validation Commands

**Using just commands (recommended):**
```bash
# Quick validation (linkml-validate only)
just validate-quick data/export/exported_tsvs/Sample.tsv

# Enhanced validation (enum + FK + quality metrics)
just validate-tsv-enhanced data/export/exported_tsvs/Sample.tsv

# Batch validate all TSV files
just validate-batch

# Batch validate specific files
just validate-batch-files data/export/exported_tsvs Sample Reads Assembly

# Generate HTML report from JSON results
just validate-report-html validation_reports/validation_report_20241115_143022.json
```

**Direct Python commands:**
```bash
# Basic validation
uv run python scripts/validate_tsv_linkml.py /path/to/file.tsv --verbose

# Enhanced validation with all features
uv run python scripts/validate_tsv_linkml.py /path/to/file.tsv \
  --enum-validate \
  --fk-validate \
  --quality-metrics \
  --tsv-dir data/export/exported_tsvs \
  --report-format all \
  --verbose

# Batch validation of all TSV files
uv run python scripts/validate_all_exported_tsvs.py \
  --tsv-dir data/export/exported_tsvs \
  --report-format all

# Generate HTML report from JSON results
uv run python scripts/generate_html_validation_report.py validation_report.json
```

### Validation Features

**1. Schema Compliance (linkml-validate)**
- Validates data structure against LinkML schema definitions
- Checks required fields, data types, and patterns
- Enforces range constraints and cardinality rules

**2. Enum Value Pre-Validation (`--enum-validate`)**
- Validates enum fields before full LinkML validation
- Checks against 23 auto-generated enums from OBO microtypes
- Handles ontology term format: `"Label <PREFIX:ID>"`
- Reports invalid enum values with valid alternatives

**3. Foreign Key Validation (`--fk-validate`)**
- Validates FK references across all TSV files
- Builds FK index from entity IDs in TSV directory
- Checks referential integrity for object_ref fields
- Handles both simple IDs and bracket notation `[EntityType:ID]`
- Validates multivalued FK arrays

**4. Data Quality Metrics (`--quality-metrics`)**
- Completeness: Percentage of non-empty values per field
- Unique values: Count of distinct values
- Value distribution: Top 10 most common values
- Numeric statistics: min, max, mean, median, stdev (for numeric fields)
- Outlier detection: Z-score based outlier identification

**5. Multi-Format Reporting (`--report-format`)**
- **console**: Human-readable terminal output (default)
- **json**: Machine-readable JSON with full validation results
- **csv**: Tabular format for spreadsheet analysis
- **all**: Generate all formats simultaneously

**6. HTML Report Generation**
- Interactive HTML reports with filtering and sorting
- Summary cards with pass/warning/error counts
- Expandable file sections (auto-expand files with errors)
- Quality metrics visualization with progress bars
- Detailed validation issue tables with entity IDs and line numbers

### Field Mapping (Automatic)

TSV column names are automatically mapped to LinkML schema slots:
- Direct mapping: `sample_id` → `sample_id`
- Class prefix removal: `id` → `sample_id` (when validating Sample class)
- Special mappings: `material_term_id` → `sample_material`
- ASV data maps to OTU class
- Process/Sample/Location/Community map directly to schema classes
- Unmapped columns are reported but don't cause validation failures

### Validation Workflow Examples

**Example 1: Validate single file with full checks**
```bash
just validate-tsv-enhanced data/export/exported_tsvs/Reads.tsv
# Output:
# - Console report with enum/FK issues
# - JSON report: validation_reports/validation_report_TIMESTAMP.json
# - CSV report: validation_reports/validation_report_TIMESTAMP.csv
# - Quality metrics for all fields
```

**Example 2: Batch validate and generate HTML**
```bash
# Step 1: Batch validate all TSVs
just validate-batch

# Step 2: Generate HTML report
just validate-report-html validation_reports/batch_TIMESTAMP/validation_report_TIMESTAMP.json

# Step 3: Open HTML in browser
open validation_reports/batch_TIMESTAMP/validation_report_TIMESTAMP.html
```

**Example 3: Validate specific entity types**
```bash
# Only validate Sample, Reads, and Assembly files
just validate-batch-files data/export/exported_tsvs Sample Reads Assembly

# Outputs to: validation_reports/batch_TIMESTAMP/
```

### Validation Output Structure

**JSON Report Format:**
```json
{
  "validation_date": "2024-11-15T14:30:22",
  "files": [
    {
      "filename": "Sample.tsv",
      "total_records": 1523,
      "pass_count": 1520,
      "warning_count": 2,
      "error_count": 1,
      "pass_rate": 0.998,
      "record_results": [
        {
          "record_line": 42,
          "entity_id": "SAMPLE123",
          "status": "ERROR",
          "results": [
            {
              "status": "ERROR",
              "message": "Invalid enum value",
              "field": "sample_material",
              "value": "unknown_material",
              "expected": "One of: soil, sediment, water, ..."
            }
          ]
        }
      ],
      "quality_metrics": {
        "sample_id": {
          "completeness": 100.0,
          "unique_count": 1523,
          "non_empty_count": 1523
        }
      }
    }
  ]
}
```

### Legacy Validation Scripts

For backward compatibility, shell scripts are still available:
```bash
./validate_small_files.sh   # Batch validation for files <10K records
./validate_large_files.sh   # Validation for large TSV files with timeout handling
./validate_all.sh           # Comprehensive validation of all TSV files
```

**Note:** These scripts use basic linkml-validate without enhanced features. Use `just validate-batch` for full validation capabilities.
