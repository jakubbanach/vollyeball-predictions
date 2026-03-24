### Volleyball Match Outcome Prediction
This project focuses on predicting the outcomes of volleyball matches using machine learning techniques. The dataset used in this project is sourced from Kaggle and includes historical match data, team statistics, and player information.

Before running the code, ensure you have the following files in the specified directories:
- `data/kaggle/Mens-Volleyball-PlusLiga-2008-2023.csv` - The main dataset containing historical volleyball.
You can download it from [Kaggle](https://www.kaggle.com/datasets/kacpergregorowicz/-mens-volleyball-plusliga-20082022).

### Instructions to run the code
1. Make sure you have Python 3.8 or higher installed on your machine.
2. Install the required packages using pip:
   ```
   pip install -r requirements.txt
   ```
3. Run the Jupyter notebooks in the following order:
    - `1_data_overview.ipynb` - to understand the dataset.
    - `2_data_scraper.ipynb` - to scrape new data (seasons 2022/2023 - 2025/2026).
    - `3_adding_features.ipynb` - to add neccessary features to the newly scraped data.
    - `4_elo_comparison.ipynb` - to compare different ELO rating systems and add ELO features to the datasets. 
    - `5_elo_model_learning.ipynb` - to train models on ELO features and generate predictions for new data.