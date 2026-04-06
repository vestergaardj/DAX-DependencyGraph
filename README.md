# DAX Dependency Graph & Complexity Audit

A Microsoft Fabric Notebook tool that analyzes DAX measure dependencies in Power BI semantic models using [Semantic Link](https://learn.microsoft.com/fabric/data-science/semantic-link-overview).

## What it does

The tool extracts all DAX measures from a semantic model, parses their expressions to detect inter-measure references, and builds a directed dependency graph. It then runs five analyses:

| # | Analysis | Output |
|---|---|---|
| 1 | Dead measure detection | Measures never referenced by any other measure |
| 2 | Root measure detection | Foundation measures with zero outgoing dependencies |
| 3 | Circular reference detection | All cycles in the dependency graph |
| 4 | Multi-dimensional complexity scoring | Weighted score per measure |
| 5 | Visual dependency DAG | Static matplotlib graph + interactive pyvis HTML graph |

Results are compiled into a ranked audit report with risk ratings (Critical / High / Medium / Low).

## Complexity scoring

Each measure receives a weighted composite score across six dimensions:

| Metric | Weight | What it captures |
|---|---|---|
| `CALCULATE` / `CALCULATETABLE` count | 3 | Context-transition calls |
| Max parenthesis nesting depth | 1 | Expression readability |
| Branching (`IF` / `SWITCH`) | 2 | Conditional logic paths |
| Filter functions (`FILTER`, `ALL`, `ALLEXCEPT`, etc.) | 2 | Filter-context manipulation |
| Dependency depth (longest graph path) | 2 | Transitive dependency chain length |
| Fan-out (direct dependencies) | 1 | Number of referenced measures |

## Prerequisites

- **Runtime**: Microsoft Fabric Notebook (PySpark / Python 3.10+)
- **Libraries**: `semantic-link` (`sempy.fabric`), `networkx`, `matplotlib`, `pyvis` (optional)
- **Permissions**: ReadWrite access to the target semantic model
- **XMLA endpoint**: Enabled on the workspace (default for Premium / Fabric capacities)

## Setup

1. Upload the notebook to a Fabric workspace
2. Open the notebook and edit the **Configuration** cell:
   ```python
   WORKSPACE_NAME = None                      # None = current workspace
   DATASET_NAME   = "YourSemanticModelName"   # Exact name of the semantic model
   ```
3. Run All

## Notebook structure

| Section | Description |
|---|---|
| Title & Abstract | Problem statement and solution overview |
| Prerequisites | Required libraries, permissions, and environment |
| Configuration | Two user-configurable parameters |
| Step 1 | Extract measures via `sempy.fabric.list_measures()` |
| Step 2 | Parse DAX expressions to find measure-to-measure references |
| Step 3 | Build a NetworkX directed graph from parsed dependencies |
| Step 4 | Detect dead (unreferenced) and root (no-dependency) measures |
| Step 5 | Detect circular reference chains using Johnson's algorithm |
| Step 6 | Score each measure's complexity across multiple dimensions |
| Step 7 | Visualize the dependency graph (static + interactive) |
| Step 8 | Generate a ranked audit report with risk ratings |
| Cleanup | Summary and next steps |

## Key libraries

- **[sempy.fabric](https://learn.microsoft.com/python/api/semantic-link-sempy/)** - Semantic Link SDK for accessing Power BI semantic models
- **[NetworkX](https://networkx.org/)** - Graph construction, cycle detection, path analysis
- **[matplotlib](https://matplotlib.org/)** - Static dependency graph rendering
- **[pyvis](https://pyvis.readthedocs.io/)** - Interactive zoomable HTML graph (optional)

## DAX parsing approach

The parser uses a 3-pass strategy to correctly identify measure references:

1. Strip string literals (`"..."`) to avoid false positives
2. Strip comments (`//` and `/* */`)
3. Extract `[BracketName]` patterns not preceded by a table qualifier, then cross-reference against the known set of measure names

## Output

- Console summaries at each step (measure count, graph stats, dead/root measures, cycles)
- Top-20 most complex measures table
- Color-coded dependency graph (nodes colored by complexity score)
- Interactive HTML graph with hover tooltips showing DAX expressions
- Final audit report with risk-rated rows sorted by complexity

## License

This tool was built for the [Fabric Semantic Link Developer Experience Challenge](https://community.fabric.microsoft.com) (April 2026).
