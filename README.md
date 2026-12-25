# Fabric IQ ontology tutorial: files for the video

Everything you need to build the Lakeshore Retail ontology with me, step by step.

**[Download all the files as one zip](https://github.com/RaviChanduEdru/fabric-ontology-lakeshore/archive/refs/heads/main.zip)**

| File | Where you use it |
|---|---|
| `nb_lakeshore_prepare.ipynb` | Step 1. Turns the CSV files into tables and four filtered views |
| `descriptions.md` | Steps 2 and 3. Descriptions, keys, synonyms, metadata and the 10 relationships |
| `rules.md` | Step 3. The six business rules |
| `mcp.json` | Step 5. The VS Code file for the ontology's MCP endpoint. Put in your two IDs |
| `graph-query.gql` | Step 6. The graph query |
| `data` | Step 1. Microsoft's sample data: 7 CSV files and `SalesReport.pbix` |

## About the sample data

The files in `data` are unchanged copies from [Microsoft's Fabric samples](https://github.com/microsoft/fabric-samples/tree/main/docs-samples/iq/ontology/new-experience). Copyright (c) Microsoft Corporation, shared under the MIT License: see `data/LICENSE-Microsoft.txt`. I copied them on 25 December 2026, so check Microsoft's page for newer versions.

## Before you run the notebook

1. Create a lakehouse called `lakeshore_lh`, with schemas on.
2. Upload six of the CSV files to Files. Leave out `refrigeration_telemetry.csv`: it goes into the eventhouse.
3. Import `SalesReport.pbix` into the same workspace.
4. Import the notebook, connect it to your lakehouse, and run all cells.

At the end you should see 9 locations: 6 stores and 3 distribution centers.

## Good to know

- `InventoryStatus`: 1 means at risk, and 0 means healthy. In the sample data, the 3 rows with 1 are the ones below safety stock.
- `Product` is a reserved word in the graph query, so it needs backticks.
- The sample data ends in August 2026. That is why the first rule explains what "recent" means.
