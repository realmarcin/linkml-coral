# OBO microtype integration

Moved from the root `CLAUDE.md`, which points here. It covers how the schema's semantic types, enums and slot microtype annotations derive from the CORAL OBO file, how to regenerate them, and the OBO parser utility. Paths in code spans are relative to the repository root.

## OBO Microtype Integration

The schema integrates semantic type definitions from CORAL's `context_measurement_ontology.obo`, which defines **298 microtypes** with the `ME:` prefix. Microtypes provide semantic meaning and validation rules for data fields.

**Microtype categories:**
- **oterm_ref**: Controlled vocabulary types (enums) - e.g., ReadType, SequencingTechnology, Strand
- **string**: Text with patterns - e.g., Date (YYYY-MM-DD), Time (HH:MM:SS), Link (URLs)
- **int/float**: Numeric measurements - e.g., Count, Depth, Elevation, Rate
- **object_ref**: Foreign key references to other entities

**Schema components derived from OBO:**

1. **Semantic Types** (10 reusable types in `types:` section):
   - `Date`, `Time`, `Link` - String-based with patterns
   - `Latitude`, `Longitude` - Float with range constraints
   - `Count`, `Size`, `Rate` - Numeric with constraints
   - `Depth`, `Elevation` - Measurement types with units

2. **Enums** (23 auto-generated from OBO in `enums:` section):
   - `ReadTypeEnum` (Paired End, Single End)
   - `SequencingTechnologyEnum` (Illumina, Pacbio, Nanopore)
   - `StrandEnum` (Forward, Reverse Complement)
   - `CommunityTypeEnum` (Isolate Community, Enrichment, Assemblage, Environmental Community)
   - ...and 19 more covering biological, chemical, and experimental contexts

3. **Microtype Annotations** (on all 105 slots):
   - `microtype`: ME: term defining semantic meaning
   - `microtype_data_type`: Data type category (string, int, float, oterm_ref, object_ref)
   - `type_term`: Original ME: term from typedef.json

**Regenerating enums from OBO:**
```bash
# Auto-generate enum definitions from OBO file
uv run python scripts/generate_enums_from_obo.py --obo CORAL/example/enigma/ontologies/context_measurement_ontology.obo --output generated_enums.yaml

# Update schema with new enums and types
uv run python scripts/update_schema_with_microtypes.py --dry-run  # Preview changes
uv run python scripts/update_schema_with_microtypes.py            # Apply changes
```

**OBO Parser Utility** (`src/linkml_coral/utils/obo_parser.py`):
- Parses OBO format ontology files
- Extracts microtypes and their properties (data_type, valid_units, etc.)
- Builds term hierarchies and relationships
- Used by enum generator and schema update scripts
