# Mineral Similarity Search

An interactive Julia + Dash app to explore a minerals dataset, compute nearest neighbors by multiple similarity metrics, and visualize results with a radar chart and comparison table.

## Features

   - Browse and filter a minerals table (sortable/searchable).

   - Similarity search with four metrics:

   - Ruzicka (Weighted Jaccard) : robust for non-negative/compositional data.

   - Cosine Similarity : angle-based, scale-invariant.

   - Manhattan (L1) Distance : sum of absolute differences.

   - Euclidean (L2) Distance : straight-line distance.

   - Radar chart to compare property profiles.

   - Comparison table with scores/distances and key attributes.

## Dataset

This project uses a comprehensive mineral dataset, which is available on Kaggle.
[Comprehensive Database of minerals
](https://www.kaggle.com/datasets/vinven7/comprehensive-database-of-minerals/data)

## Quick Start
### Requirements
- Julia 1.8+
- Packages: `Dash`, `CSV`, `DataFrames`, `PlotlyJS`

### Install

```julia --project=. -e 'using Pkg; Pkg.activate("."); Pkg.add(["Dash","CSV","DataFrames","PlotlyJS"]); Pkg.precompile()' ```

### Running the Application
```julia App.jl```


Open your web browser and navigate to http://localhost:8050 to access the dashboard.
