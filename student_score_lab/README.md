# Student Score Lab

Open the three notebooks in order, starting with 01. It generates the data and records the baseline and patch runs in `outputs/scoreboard.csv`. Notebook 02 fits the score model. Notebook 03 uses that model for comparison. The saved run uses 70 as the pass mark. To repeat the 60-point experiment, make a separate copy, change the cutoff in 01 and the linear comparison in 03, then run all three in order.

## Running the lab

Use Python 3.12. From this lab folder, run the following commands.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open the notebook inside `notebooks/` and select **Restart Kernel and Run All Cells**. Keep `src/` and `data/` in place. Save once all cells finish. The data is synthetic.
