# EVRPBTW: Electric Vehicle Routing Problem with Backhauls and Time Windows

Horus University in Egypt, Faculty of AI, Data Science Department.
Student: Rozalenda Taher Saleh Abbas Salem (ID 8241017).

Routing of electric vehicles serving delivery (linehaul) and pickup (backhaul) customers with time windows,
signed cargo load, linehaul-before-backhaul precedence and a battery model with optional charging stations.
Solved with Google OR-Tools on the benchmark instance `r201_C25B3`.

## Main results
| Method (same data, constraints, 6-vehicle fleet) | Distance | Vehicles |
|---|---|---|
| Time-oriented nearest-neighbour heuristic | 753.3 | 3 |
| OR-Tools PATH_CHEAPEST_ARC only | 526.7 | 4 |
| OR-Tools PCI + Guided Local Search (best) | **520.2** | 5 |

The best plan is 31% shorter than the best rule-based heuristic and has zero time-window, load, precedence and depot-deadline violations.
It stays feasible until all travel and service times grow by about 65% at once.

## Structure
- `notebook/` full analysis (STEP 1-35)
- `report/` final report (PDF and DOCX)
- `presentation/` slides
- `results/`, `figures/` CSV tables and figures produced by the notebook
- `data/` put the dataset ZIP here

## Run
```
pip install -r requirements.txt
```
1. Download the dataset from Dryad: https://doi.org/10.5061/dryad.6hdr7srbv
2. Put `doi_10_5061_dryad_6hdr7srbv__v20250702__1_.zip` in the same folder as the notebook (or upload it in Colab).
3. Run all cells of `notebook/EVRPBTW_Project_revised.ipynb` (about 10 minutes).

Solver runs are time-limited, so small differences between runs are possible.

## Data citation
Peng, D. (2025). Routing short-haul trucks under the uncertainties of travel time and service time [Dataset]. Dryad. https://doi.org/10.5061/dryad.6hdr7srbv
