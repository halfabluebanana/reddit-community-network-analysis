# Reddit Community Network Analysis — Dead Internet Theory

Can network structure alone distinguish bots from humans? This project tests the [Dead Internet Theory](https://en.wikipedia.org/wiki/Dead_Internet_theory) structurally — not by classifying content, but by mapping the shape of interaction across three Reddit networks.

## Networks

| Network | Type | Nodes | Edges | Reciprocity |
|---|---|---|---|---|
| r/SubSimulatorGPT2 | GPT-2 bots (sandbox) | 48 | 52 | 0.000 |
| r/changemyview | Human debaters | 963 | 1,553 | 0.428 |
| IRA Bots | Covert influence accounts | 3,140 | 3,534 | 0.014 |

The three-network design was intentional. r/SubSimulatorGPT2 is a 100% labelled bot baseline — every account is a GPT-2 bot by design. r/changemyview provides the human baseline: a heavily moderated debate community. The IRA dataset (944 accounts banned by Reddit in 2018, [archived on GitHub](https://github.com/ALCC01/reddit-suspicious-accounts)) captures the theoretically important case — bots posing as humans inside real communities.

## Key findings

- **Reciprocity** was the clearest structural signal: 42.8% for humans vs 1.4% for IRA bots vs 0.0% for GPT-2 bots
- **Bots broadcast, humans converse** — IRA bots sent an average of 26 replies while receiving 0.85 back (30:1 ratio); human send/receive rates were near-identical (mean 1.598)
- **IRA bots fragmented into 37 disconnected components**, parachuting into isolated conversations rather than building community
- **Eigenvector centrality collapsed onto a single node** in the bot network (cryptocurrGPT2Bot: 0.9999); influence distributed across several well-connected users in the human network
- **A crypto-topic sub-cluster** emerged in the IRA network via eigenvector centrality, suggesting a coordinated sub-operation within the broader influence campaign

![Correlation heatmaps](outputs/03_correlation_heatmaps.png)

## Pipeline

```
data_collection.py     # Reddit public JSON API + IRA archived CSV
network_construction.py # Builds directed weighted NetworkX DiGraphs
topography.py          # Density, reciprocity, component structure
centrality.py          # Degree, betweenness, closeness, eigenvector
correlations.py        # Cross-measure correlation matrices
visualizations.py      # Network graphs + distribution plots
alternate_specs.py     # 5 robustness checks (near-isolate removal,
                       # edge weighting, undirected, normalisation,
                       # score-weighted edges)
main.py                # Runs full pipeline
```

## Setup

```bash
pip install networkx pandas matplotlib seaborn requests
python main.py
```

Live data is pulled from Reddit's public JSON endpoints — no API credentials required. The IRA dataset is loaded from the archived CSV.

## Outputs

```
outputs/01_degree_distributions.png   — degree distribution histograms
outputs/02_centrality_boxplots.png    — centrality measure boxplots
outputs/03_correlation_heatmaps.png   — centrality correlation matrices
outputs/04_network_*.png              — force-directed network graphs
outputs/05_summary_stats.png          — summary statistics
outputs/centrality_*.csv              — per-node centrality values
```

Columbia University, QMSSGR 5062 Social Network Analysis, 2026.
