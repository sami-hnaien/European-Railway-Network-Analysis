# European Railway Network Analysis

A Network Science and Machine Learning project that models selected European railway **services** as a graph using GTFS timetable data.

## Project overview

The project combines GTFS Schedule feeds from selected European railway operators and studies how their recorded train services are connected.

- **Nodes:** GTFS stops/stations (feed-specific `stop_id` values).
- **Directed edges:** consecutive stops in a recorded trip. For example, a trip A → B → C creates A → B and B → C.
- **Edge weights:** repeated occurrences of a connection are aggregated in a `trip_count` attribute when available.
- **Main graph:** directed; an undirected projection is used for analyses that require an undirected graph.

> **Scope:** This is a train-services network built from the selected timetable feeds. It is not a map of physical railway tracks, passenger flows, train frequencies in real time, or a guaranteed complete representation of every railway service in Europe. Results depend on the operators and timetable periods covered by the input feeds.

## Analysis workflow

1. Load and prepare the GTFS data.
2. Build the directed railway-services graph.
3. Examine basic network statistics, including nodes, edges, density and degree.
4. Analyse connected components and the giant component.
5. Calculate clustering and shortest-path measures.
6. Compare the observed network with an Erdős–Rényi random graph.
7. Detect communities using the Louvain algorithm.
8. Identify structurally important stops using centrality measures.
9. Run a link-prediction experiment using Node2Vec embeddings, Hadamard edge features and Logistic Regression.
10. Discuss results, limitations and reproducibility.

## Methods and concepts

- Graph representation: directed and undirected networks
- Degree and network density
- Connected components and giant component
- Clustering coefficient, transitivity and shortest paths
- Erdős–Rényi random graph baseline
- Louvain community detection and modularity
- Degree, betweenness and closeness centrality
- Node2Vec, node embeddings and link prediction
- Logistic Regression and ROC-AUC evaluation

## Data

The notebook expects GTFS Schedule ZIP files in:

```text
data/
└── gtfs_feeds/
    ├── operator_feed_1.zip
    ├── operator_feed_2.zip
    └── ...
```

The project has been developed with feeds representing selected services in Austria, Belgium, France, Germany (long-distance and regional), Italy (Trenord), the Netherlands, Spain and Switzerland.

### Obtaining the data

1. Find the relevant railway feeds in the [Mobility Database](https://mobilitydatabase.org/).
2. Download the GTFS Schedule ZIP files for the operators and timetable periods you want to analyse.
3. Check each feed's licence and terms of use.
4. Place the ZIP files in `data/gtfs_feeds/`.
5. Record the publisher, country/operator, licence, timetable period and download date for each feed.

The raw GTFS ZIP files are intentionally excluded from this Git repository. Their licences and file sizes may differ. Follow the terms supplied by each data publisher; this project's MIT code licence does not apply to third-party GTFS data.

## Installation

Python 3.10 or later is recommended.

Clone the repository and enter its directory:

```bash
git clone https://github.com/<YOUR-USERNAME>/<YOUR-REPOSITORY>.git
cd <YOUR-REPOSITORY>
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter lab
```

Open the notebook in `notebooks/` and run the cells after placing the GTFS ZIP files in the expected data folder.

## Repository structure

```text
.
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── European_Railway_Network_Analysis.ipynb
├── data/
│   └── gtfs_feeds/          # local GTFS ZIP files; not committed
└── outputs/                 # generated results, if included
```

## Interpretation and limitations

- Coverage is limited to the GTFS feeds and timetable periods supplied to the notebook.
- GTFS stop IDs are feed-specific. The same physical station may appear under different IDs in different feeds and is not necessarily reconciled into one physical station.
- The graph represents consecutive stops in scheduled trips, not the underlying track infrastructure.
- An undirected projection removes edge direction and should be interpreted accordingly.
- The Erdős–Rényi baseline does not preserve the railway network's degree sequence, geography, timetable constraints or community structure.
- Link prediction is an experimental held-out link-reconstruction task. A predicted link is not evidence of an actual train service, and the experiment is not a forecast of future timetable changes.
- Results can change when feeds, timetable periods, preprocessing choices or software versions change.

## References

- [Mobility Database](https://mobilitydatabase.org/) — GTFS feed catalogue.
- [GTFS Schedule Reference](https://gtfs.org/documentation/schedule/reference/) — official GTFS table and field definitions.
- [NetworkX documentation](https://networkx.org/documentation/stable/) — graph construction and network analysis.
- Grover, A. and Leskovec, J. (2016). [node2vec: Scalable Feature Learning for Networks](https://arxiv.org/abs/1607.00653).

## Author

**Sami Hnaien**

This project was developed for academic study in Network Science and Machine Learning.
