# Scripts

These Python scripts support the DCCI experiments.

- `run_experiments.py` runs an implementation on images in a dataset folder and records timing results in a CSV file.
- `plot_results.py` reads the experiment CSV file and generates performance graphs.
- `show_examples.py` runs the CUDA implementation on selected images and displays or saves the input/output comparisons.
- `MPI_experiment.py` runs the MPI experiment.
- `make_report.py` runs the OpenMP experiment and generates its report.

## Examples

Run experiments:

```bash
python run_experiments.py --exe ./dcci_seq --label seq --data ../Dataset --csv results.csv --repeats 5

Generate graphs:
python plot_results.py results.csv --out graphs

For each script's available options, run:
python SCRIPT_NAME.py --help
