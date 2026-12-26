# Mall Customer Segmentation

An unsupervised machine learning project that groups mall customers according to their annual income and spending score.

## Project Objective

The objective is to identify meaningful customer segments that can help a mall understand customer behaviour and plan targeted marketing strategies.

## Dataset

- **Dataset:** Mall Customer Segmentation Dataset
- **File:** `data/Mall_Customers.csv`
- **Records:** 200 customers
- **Source:** Instructor-provided dataset

Important columns:

- `CustomerID`
- `Gender`
- `Age`
- `Annual Income (k$)`
- `Spending Score (1-100)`

The main clustering features are `Annual Income (k$)` and `Spending Score (1-100)`.

## Algorithms Used

1. K-Means Clustering
2. Agglomerative Hierarchical Clustering
3. DBSCAN

## Evaluation Methods

- Elbow Method
- Silhouette Score
- Cluster-size comparison
- Scatter plot visual inspection
- Customer segment profiling

## Verified Results

| Algorithm | Clusters | Noise Points | Silhouette Score |
|---|---:|---:|---:|
| K-Means | 5 | 0 | 0.553942 |
| Hierarchical Clustering | 5 | 0 | 0.553809 |
| DBSCAN | 2 | 8 | 0.387558 |

K-Means produced the best Silhouette Score for this dataset. Five clusters were selected using the Elbow Method and Silhouette Score.

## Customer Segments

The K-Means clusters can be interpreted as:

- High-income, low-spending customers
- Low-income, low-spending customers
- High-income, high-spending customers
- Low-income, high-spending customers
- Middle-income, medium-spending customers

These interpretations are based on the average income and spending score of each cluster.

## Project Structure

```text
Mall_Customer_Segmentation_Deliverables/
│
├── data/
│   └── Mall_Customers.csv
│
├── figures/
│   └── Generated visualisations
│
├── Mall_Customer_Segmentation.ipynb
├── Mall_Customer_Segmentation_Project_Report.docx
├── Mall_Customers.csv
├── README.md
├── Readme.txt
├── requirements.txt
└── .gitignore
```

## How to Run

1. Install Python and Jupyter Notebook.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
```

3. Open the project folder in a terminal.
4. Start Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Mall_Customer_Segmentation.ipynb`.
6. Run all cells from top to bottom.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Jupyter Notebook

## Limitations

- The main clustering uses only annual income and spending score.
- The dataset contains 200 customers.
- Customer behaviour may change over time.
- DBSCAN results depend on its parameter values.

## Conclusion

The project successfully identified five useful customer segments using K-Means clustering. These segments can support targeted offers, loyalty programmes, premium services, and budget-friendly promotions.

