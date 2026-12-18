# Beyond the Light

**Can a model tell confirmed exoplanets from false positives around stars it has never seen?**

<p align="center">
  <img src="assets/kepler.jpg" width="54%" alt="The Kepler spacecraft against a dense field of stars">
  <img src="assets/kepler-11.jpg" width="43%" alt="Planets crossing the face of the star Kepler-11">
</p>

*Artist's concepts of the [Kepler spacecraft](https://science.nasa.gov/resource/kepler-in-space-artist-concept/) and the [Kepler-11 planetary system](https://science.nasa.gov/photojournal/kepler-11-planetary-system-artist-concept/) by NASA/Ames/JPL-Caltech.*

When a planet passes in front of its star, the star briefly appears dimmer. Kepler recorded these dips in brightness, but other events can produce similar signals. This project uses measurements from the Kepler catalog, such as transit depth, orbital period, and stellar radius, to distinguish the two classes.

[Read the notebook](notebooks/final_notebook.ipynb) · [View the model card](docs/model_card.pdf) · [Explore the results](results/)

## Run the project

Start with [`final_notebook.ipynb`](notebooks/final_notebook.ipynb). It runs independently of the earlier notebooks and downloads the [Kepler Objects of Interest table](https://exoplanetarchive.ipac.caltech.edu/TAP/sync?query=select+*+from+cumulative&format=csv) directly from the NASA Exoplanet Archive. Keep your internet connection active during the download. The notebook creates the training and test sets in memory.

### Google Colab

Download the notebook, open [Google Colab](https://colab.research.google.com/), and choose **File → Upload notebook**. Select the file, then choose **Runtime → Run all**. The notebook is written in Brazilian Portuguese.

### Local JupyterLab

The original run used Python 3.14.7. With Git and Python 3.14 installed, run these commands in a terminal on macOS or Linux.

```bash
git clone https://github.com/lucao-py/beyond-the-light.git
cd beyond-the-light
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab notebooks/final_notebook.ipynb
```

On Windows PowerShell, replace the environment creation and activation commands with `py -3.14 -m venv .venv` and `.\.venv\Scripts\Activate.ps1`.

In JupyterLab, select the Python kernel from your virtual environment and choose **Kernel → Restart Kernel and Run All Cells**. The hyperparameter search takes the longest.

The last cell records package versions and overwrites three files in `results/` with the current run's [cross-validation scores](results/cv_scores.csv), [grid search results](results/grid_search.csv), and [test predictions](results/test_predictions.csv). In Colab, download these files before the session ends if you want to keep them.

## How the model was evaluated

The November 23, 2026 catalog snapshot contained 9,564 Kepler Objects of Interest. The analysis used **2,748 confirmed planets** and **4,839 false positives**. The remaining 1,977 candidates had no definitive label and were excluded. The live catalog and Colab package versions can change, so a new run may produce different results.

Several signals can come from the same star, as the Kepler-11 illustration shows. To test how well the model handles new stars, all signals from a given star stayed together in both the 80/20 split and cross-validation.

The notebook compares five classifiers across three random seeds. Each pipeline fits preprocessing and feature selection on the training portion of each fold. Gradient boosting had the highest mean ROC-AUC and was selected for tuning with nested cross-validation. The final model uses **33 features** and excludes uncertainty estimates because they may have changed during follow-up observations.

## Test results

On 1,519 objects from 1,335 stars, the model correctly identified **506 of 550 confirmed planets**. It missed 44 and incorrectly flagged 52 false positives as planets.

| ROC-AUC | Precision | Recall | F1 |
| ---: | ---: | ---: | ---: |
| 0.9823 | 0.9068 | 0.9200 | 0.9134 |

These results measure performance on previously classified objects. The model could help prioritize signals for review, but confirming a new planet requires independent evidence.

---

Lucas de Oliveira Santos · IA004 — Supervised Learning · Federal University of Rio Grande do Sul (UFRGS)
