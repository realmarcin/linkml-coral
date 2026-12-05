# Schema visualization and analysis

Moved from the root `CLAUDE.md`, which points here. It covers generating schema and relationship diagrams and schema analysis reports. Paths in code spans are relative to the repository root.

## Schema Visualization

**Generate ER diagrams and relationship visualizations:**
```bash
# Generate all visualizations (schema structure + relationships)
just visualize

# Or run scripts individually:
uv run python scripts/visualize_schema.py           # Schema structure diagrams
uv run python scripts/visualize_relationships.py    # Relationship-focused diagrams

# Specific formats
uv run python scripts/visualize_schema.py --no-attributes     # Simplified overview
uv run python scripts/visualize_schema.py --format all        # All formats (requires mermaid-cli)
uv run python scripts/visualize_relationships.py --format mermaid  # Mermaid only
```

**Outputs:**
- `schema_diagrams/schema_visualization.html` - Interactive HTML viewer with all diagrams
  - Schema structure with entity attributes
  - Entity relationship diagrams (Mermaid + Graphviz)
  - Navigation between sections
- `relationship_diagrams/` - Detailed relationship analysis
  - `relationships.mmd` - Mermaid ER diagram with relationship notation
  - `relationships.png/svg` - Graphviz visualization
  - `RELATIONSHIPS.md` - Comprehensive documentation
  - `relationships.txt` - Detailed text report

**Relationship visualization features:**
- Shows foreign key relationships with cardinality (one-to-one, many-to-many)
- Highlights required vs optional relationships
- Identifies self-referential relationships (hierarchies)
- Displays provenance workflow connections
- Color-coded by relationship type

## Schema Analysis

**Analyze schema structure and relationships:**
```bash
# Basic analysis report
uv run python scripts/analyze_schema.py

# Generate relationship matrix
uv run python scripts/analyze_schema.py --matrix

# Save detailed analysis
uv run python scripts/analyze_schema.py --output-dir analysis_output/ --matrix
```

Provides statistics on classes, slots, foreign keys, ontology usage, and entity relationships.
