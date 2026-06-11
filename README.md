# Credit Card Customer Segmentation with Clustering

**CSB 320 — Project 3**

This project applies unsupervised clustering algorithms (K-Means and Agglomerative Hierarchical Clustering) to two real-world datasets: credit card customer behavior and diabetes patient health metrics. The goal is to discover natural groupings in each dataset and evaluate cluster quality using silhouette and Davies-Bouldin scores.

---

## Environment Setup

### Prerequisites
- [Anaconda](https://www.anaconda.com/download) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html) installed

### Step-by-step setup

1. **Clone or download this repository**
   ```bash
   git clone <repo-url>
   cd Credit-Card-Customer-Segmentation-with-Clustering-main
   ```

2. **Create the conda environment from `requirements.yml`**
   ```bash
   conda env create -f requirements.yml
   ```

3. **Activate the environment**
   ```bash
   conda activate csb320-p3
   ```

4. **Launch Jupyter**
   ```bash
   jupyter notebook
   ```

5. **Open a notebook**
   - `credit_card.ipynb` — credit card segmentation analysis
   - `diabetes.ipynb` — diabetes patient clustering analysis

6. **Run all cells** via *Kernel → Restart & Run All*

---

## Installing / Updating Dependencies

To add a new package to the environment:
```bash
conda activate csb320-p3
conda install <package-name>
```

To export any changes back to the requirements file:
```bash
conda env export --no-builds > requirements.yml
```

To remove and recreate the environment from scratch:
```bash
conda deactivate
conda env remove -n csb320-p3
conda env create -f requirements.yml
```

