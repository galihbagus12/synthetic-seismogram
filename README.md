# Synthetic Seismogram Workflow

![Project banner](assets/banner.svg)

Synthetic seismogram generation from station coordinates, travel times, and PGA calculations.

**Project status:** RUNNABLE

## How to run

```bash
# from this repository root
jupyter notebook
```

## Special dependencies

Use `requirements.txt` in the repository root.

## Data

| File | Status |
|---|---|
| `stasiun gempa.png` | PRESENT |
| `station_utm_data.xlsx` | PRESENT |
| `station_travel_time.csv` | PRESENT |
| `stasiun gempa.png` | PRESENT |
| `station_utm_data.xlsx` | PRESENT |
| `station_travel_time.csv` | PRESENT |
| `station_latlon_data.xlsx` | PRESENT |
| `stasiun gempa.png` | PRESENT |
| `station_utm_data.xlsx` | PRESENT |
| `station_travel_time.csv` | PRESENT |

See `DATA_MANIFEST.md` for original paths and next actions.

## Notebooks

| Notebook | Status | Notes |
|---|---|---|
| `synthetic_seismogram_alternate.ipynb` | RUNNABLE |  |
| `synthetic_seismogram_pga_map.ipynb` | RUNNABLE |  |
| `synthetic_seismogram_pga_workflow.ipynb` | RUNNABLE |  |

## Generated figures

![Travel-time curves used for the synthetic seismogram workflow.](assets/figures/station_travel_time_curves.png)

*Travel-time curves used for the synthetic seismogram workflow. Source: `station_travel_time.csv`.*


## Notes

- Notebook outputs were cleared to keep the repository small; rerun a notebook to regenerate plots.
