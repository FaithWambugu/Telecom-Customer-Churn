# 🔄 SyrialTel Telecom Customer Churn Analysis
## 🔍Overview
This project develops a machine learning solution to predict customer churn for SyriaTel, a telecommunications company. Customer churn represents a significant business challenge, as each departing customer results in lost revenue and increased acquisition costs. By building a predictive model, SyriaTel can proactively identify at-risk customers and implement targeted retention strategies before customers actually leave.
The project analyzes customer behavior patterns, usage data, and service preferences to create a classification model that predicts whether a customer will churn. The final model achieves 94% accuracy and provides actionable insights for the marketing team to reduce customer departure rates.

## 💡Business and Data Understanding
- **Stakeholder Audience:**
The primary stakeholder is the head of marketing at SyriaTel, who needs data-driven insights to develop effective customer retention strategies. Secondary stakeholders include customer service management and business leadership who can implement operational changes based on the findings.
- **Business Problem:**
SyriaTel faces customer churn that directly impacts revenue and growth. Each churned customer represents lost revenue and increased acquisition costs to replace them. The company needs to move from reactive to proactive retention by identifying at-risk customers before they leave and implementing targeted interventions.
- **Dataset:**
The analysis uses SyriaTel's customer [dataset](https://www.kaggle.com/datasets/becksddf/churn-in-telecoms-dataset) containing 3,333 customer records with 21 features including:

    - Customer demographics (state, account length)
    - Service plans (international plan, voicemail plan)
    - Usage patterns (day/evening/night minutes and calls)
    - Billing information (charges across different time periods)
    - Customer service interactions
    - Churn status (target variable)

The dataset shows a class imbalance with only 14.5% of customers churning, making it a binary classification problem that requires careful handling to ensure the model can effectively identify the minority class.

## 💻 Modeling
The modeling process involved testing multiple machine learning algorithms to find the most effective approach for predicting customer churn:
**Models Tested:**

        - Logistic Regression - Baseline linear model achieving 87% accuracy
        - Decision Tree - Tree-based model with 91% accuracy
        - Random Forest - Ensemble method achieving 94% accuracy
        - XGBoost - Gradient boosting algorithm with 95% accuracy

**Data Preprocessing:**
- Feature engineering including call intensity calculations and categorical binning
- Encoding categorical variables using label encoding and one-hot encoding
- Standard scaling for numerical features
- SMOTE (Synthetic Minority Oversampling Technique) to address class imbalance

**Model Selection:**
XGBoost emerged as the top performer and was selected for hyperparameter tuning using RandomizedSearchCV. The final optimized model used:
- 70 estimators
- Maximum depth of 8
- Learning rate of 0.122
- Subsample ratio of 0.662

## 🏆Evaluation
The final XGBoost model demonstrates strong predictive performance:

**Overall Performance:**

        - Accuracy: 94% - Correctly predicts 940 out of 1000 customers
        - Precision: 96% - When predicting churn, the model is correct 96% of the time
        - Recall: 77% - Successfully identifies 77% of customers who actually churn
        - F1-Score: 78% - Balanced measure showing strong overall performance

**Business Impact Metrics:**
The model successfully balances the need to catch churning customers while minimizing false alarms. The 77% recall means the company can proactively reach 77 out of every 100 customers who would otherwise leave, while the 96% precision ensures retention efforts aren't wasted on customers unlikely to churn.

**Feature Importance:**
The most predictive factors for churn are:
- International plan status (13.7% importance)
- Voicemail plan status (13.1% importance)
- Customer service calls (7.4% importance)
- Total day minutes usage (5.7% importance)
- Geographic location, particularly New Jersey (4.1% importance)

**Model Validation:**
The model was validated using cross-validation during hyperparameter tuning and tested on a holdout set representing 30% of the original data to ensure generalization to new customers.

# 🎬Conclusion
This analysis successfully developed a predictive churn model that exceeds the target performance metrics of 75% accuracy and 70% recall. The model provides SyriaTel with a powerful tool to identify at-risk customers and reveals several actionable insights:

**Key Findings:**

- Customers without international plans or voicemail services are significantly more likely to churn
- Customer service interactions are a strong predictor of churn, particularly when issues remain unresolved
- Geographic patterns show certain states (New Jersey, Texas, Maryland) have higher churn rates
- High daytime usage combined with premium day charges creates churn risk

# ✒Business Recommendations:

- Immediate Actions: Improve customer service resolution processes and implement follow-up protocols
- Strategic Initiatives: Promote international and voicemail services to increase customer loyalty
- Geographic Focus: Target retention efforts in high-churn states
- Pricing Strategy: Review day charges for high-usage customers

**Expected Impact:**
Implementation of these recommendations could reduce churn by 25%, resulting in significant revenue retention and reduced customer acquisition costs. The predictive model enables proactive intervention rather than reactive damage control, fundamentally changing how SyriaTel approaches customer retention.
The project demonstrates the value of data-driven decision making in telecommunications and provides a scalable framework for ongoing churn prediction and prevention efforts.

# 📝Getting Started
To explore or replicate this analysis locally, follow the steps below:

# 1. 📦 Clone the Repository
           git clone https://github.com/your-username/Telecom-Customer-Churn.git
           cd Telecom-Customer-Churn
# 2. 🐍 Set Up Your Conda Environment
Make sure you have [Anaconda](https://www.anaconda.com/) installed. Then run:

        conda create --name Telecom-Customer_Churn python=3.10
        conda activate Telecom-Customer-Churn
# 3. 📚 Install Required Packages
You can install the required Python libraries using:

        pip install pandas numpy matplotlib seaborn plotly numpy sklearn
# 4. 📁 Load the Dataset
Ensure the dataset is organized in the following folder structure:

        data/
        └── Telecom Customer Churn.csv
    
Then, in your Python script or notebook, load the data using:

        import pandas as pd
        
        churn_data = pd.read_csv("data/Telecom Customer Churn.csv")
           

# 🛠Tools Used
Python:  Data cleaning, preprocessing, exploratory analysis and modelling (pandas, plotly, numpy, seaborn, matplotlib, sklearn)

# For More Information
See the full analysis in the [Jupyter Notebook](https://github.com/FaithWambugu/Telecom-Customer-Churn/blob/main/Notebook%20PDF/SyriaTel%20Customer%20Churn%20Notebook.pdf) or review this [Presentation](https://github.com/FaithWambugu/Telecom-Customer-Churn/blob/main/Presentation/SyriaTel%20Customer%20Churn%20Presentation.pdf).
