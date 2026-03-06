# Zee Entertainment: Advanced Recommendation Pipeline

# The Business Problem
Zee Entertainment needs to reduce user churn by solving "choice paralysis." This project delivers a production-ready recommendation system that suggests movies based on both user history and item similarity.

# Tech Stack & Methodology
- **Exploratory Data Analysis:** Profiled 6,000+ users to identify high-value segments (Male, 25-34).
- **Engine 1 (KNN):** Item-Item Collaborative Filtering for "Similar Content" discovery.
- **Engine 2 (SVD):** Matrix Factorization to predict individual user ratings with a **0.8706 RMSE**.
- **Libraries:** Pandas, Scikit-Learn, Surprise, Seaborn.

# Results & Impact
- **Accuracy:** Achieved a Root Mean Square Error (RMSE) of **0.8706**, enabling high-precision personalization.
- **Insights:** Identified "Executive/Managerial" professionals as a key growth demographic for premium content.

# Project Structure
- `notebooks/`: Contains the complete end-to-end Python implementation.
- `requirements.txt`: List of dependencies required to run the project.
