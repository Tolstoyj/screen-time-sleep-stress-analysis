# Screen Time, Sleep & Stress Analysis

Exploratory data analysis and machine learning notebooks for smartphone usage, productivity, sleep, and stress patterns.

## Dataset

**Data source:** [Screen Time, Sleep & Stress Analysis Dataset](https://www.kaggle.com/datasets/amar5693/screen-time-sleep-and-stress-analysis-dataset) on Kaggle

**Credits:** Dataset created and shared by **[AMAR TIWARI](https://www.kaggle.com/amar5693)**. Thank you for making this ML-ready dataset publicly available.

- **License:** CC0: Public Domain
- **Records:** 50,000 user records
- **Features:** Age, Gender, Occupation, Device_Type, Daily_Phone_Hours, Social_Media_Hours, Work_Productivity_Score, Sleep_Hours, Stress_Level, App_Usage_Count, Caffeine_Intake_Cups, Weekend_Screen_Time_Hours

## Notebooks

| Notebook | Description |
|----------|-------------|
| `Screen_Time_Sleep_Stress_EDA_Draft.ipynb` | Full EDA: data quality, distributions, correlations, feature engineering, stress prediction |
| `User_Segmentation_Clustering_Draft.ipynb` | Behavioral clustering with K-Means & DBSCAN, PCA/t-SNE/UMAP visualization, persona naming |
| `Demographic_Deep_Dive_Draft.ipynb` | Age, gender, and occupation segment analysis |

## Setup

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn
```

Place `Smartphone_Usage_Productivity_Dataset_50000.csv` in the project root, or update the `DATA_PATH` in each notebook to point to your data location.

**On Kaggle:** Use path `/kaggle/input/screen-time-sleep-and-stress-analysis-dataset/Smartphone_Usage_Productivity_Dataset_50000.csv`

## License

Notebooks: MIT (or your preferred license).  
Dataset: CC0 Public Domain (see Kaggle dataset page).
