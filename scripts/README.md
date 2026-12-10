# Scripts

These Python scripts support DCCI experiments and result visualization.

- `run_experiments.py` runs an implementation on the images in a dataset folder and records the timing results in a CSV file.
- `plot_results.py` reads the CSV file and generates performance graphs.
- `show_examples.py` runs an implementation on selected images and displays or saves input/output comparisons.
- `MPI_experiment.py` contains the MPI experiment helper.
- `make_report.py` contains the report-generation helper.

## Examples

Run experiments:

```bash
python run_experiments.py --exe ./dcci_seq --label seq --data ../Dataset --csv results.csv --repeats 5

Generate graphs:
python plot_results.py results.csv --out graphs

For each script's available options, run:
python SCRIPT_NAME.py --help
