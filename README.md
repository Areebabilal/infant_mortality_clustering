# Clustering Countries by Infant Mortality Trends (1960–2021)

Data Mining project 

Overview
This project groups 117 countries based on their infant mortality rates
(deaths before age 1 per 1,000 live births) from 1960 to 2021, to find
countries with similar trends and those that went against the overall decline.

 Research Questions
1. How many groups of countries share similar infant mortality trends, and how do they differ?
2. Which countries saw sudden increases, and what events might explain them?

Method
- Exploratory data analysis (trends, outliers, income and region comparison)
- Data scaling with StandardScaler
- K-means clustering (k = 4), chosen using the elbow method and silhouette score
- Hierarchical (Ward) clustering for comparison
- PCA for 2D visualisation

 Key Findings
- Average infant mortality fell from 98.1 (1960) to 17.9 (2021)
- Four clusters: persistently high, high but declining, rapid catch-up, and low mortality
- Clusters closely match World Bank income groups
- Temporary rises linked to crises in Rwanda, Bangladesh, Sudan, Haiti and Syria

 Repository Contents
| File | Description |


 `infant_mortality_clustering.ipynb` | Python code (Google Colab) |
 `data/T1.csv` | Infant mortality rates by country (1960–2021) |
 `data/T2.csv` | Country metadata (income group, region) |
 `data/T3.csv` | Indicator information |

 How to Run
1. Open the .ipynb file in Google Colab or Jupyter Notebook
2. Upload the files from the `data` folder
3. Run all cells in order

 Tools
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Google Colab

