# **AI-Powered-Automated-Data-Cleaning & Intelligent-Data-Analysis-Assistant**

An intelligent data analytics application that automates dataset exploration, data cleaning, data quality checks, KPI generation, interactive visualization, AI-powered question answering, and sales forecasting.

# ***Project Overview***

The AI-Powered Data Cleaning & Analytics Assistant is a Python-based application designed to simplify the data analysis process. It allows users to upload CSV or Excel datasets, identify data quality issues, clean data, generate business insights, explore interactive dashboards, ask questions using natural language, and forecast future sales.

The application combines traditional data analytics techniques with AI and machine learning to transform raw datasets into meaningful business insights.

# ***Key Features***

# ***1. Dataset Upload & Exploration***

- Upload CSV and Excel files.
- Preview uploaded datasets.
- View total rows and columns.
- Explore column names and data types.
- Generate basic statistical summaries.

# ***2. Automated Data Profiling***

- Identify missing values.
- Calculate missing value percentages.
- Detect duplicate records.
- Analyze unique values.
- Generate column-wise data profiles.
- Identify potential data quality issues.

# ***3. Automated Data Cleaning***

- Remove unnecessary spaces from column names and text values.
- Convert empty strings into missing values.
- Remove completely empty columns.
- Remove duplicate records.
- Handle missing numeric values using median.
- Handle missing categorical values using mode.
- Generate a data cleaning report.

# ***4. Advanced Data Quality Checks***

- Detect potential data type mismatches.
- Convert suitable numeric columns.
- Identify date-related columns for date conversion.
- Detect invalid numeric values.
- Identify potential outliers using the IQR method.
- Generate conversion, invalid-value, and outlier reports.

# ***5. Business KPI Analysis***

- Generate key business performance indicators.
- Calculate total revenue when suitable columns are available.
- Calculate total orders and average order value when relevant fields are detected.
- Analyze unique customers and total quantities when available.
- Identify product performance.
- Analyze sales trends.

# ***6. Interactive Business Intelligence Dashboard***

- Create interactive charts using Plotly.
- Visualize revenue and other numerical metrics.
- Analyze category-wise performance.
- Explore monthly trends when date information is available.
- View metric distributions and top-performing records.
- Filter data and download filtered results.

# ***7. AI-Powered Data Assistant***

- Integrated with a locally running Ollama language model.
- Ask questions about uploaded datasets using natural language.
- Generate dataset summaries and analytical insights.
- Perform supported aggregations and group-by analysis.
- Identify top values and trends.
- Display analysis results with AI-generated explanations.

# ***8. Machine Learning Sales Forecasting***

- Prepare historical data for forecasting.
- Aggregate sales data by month.
- Apply Linear Regression to estimate future sales trends.
- Generate forecasts for the selected forecast period.
- Visualize historical and predicted sales.
- Display forecast summaries and downloadable results.

# ***Project Workflow***

The application follows an eight-step data analytics workflow:

# ***Step 1: Upload & Explore Dataset***

The user uploads a CSV or Excel file.

The application reads the dataset and displays:

- Dataset preview
- Number of rows and columns
- Column names and data types
- Basic statistical information

# Output: Uploaded raw dataset and initial overview.

# ***Step 2: Data Profiling***

The application examines the dataset to understand its structure and quality.

It checks:

- Missing values
- Duplicate records
- Unique values
- Empty columns
- Potential data quality issues

# Output: Dataset profile and quality report.

# ***Step 3: Basic Data Cleaning***

The application performs basic cleaning operations to improve data consistency.

It:

- Removes unnecessary spaces.
- Handles empty values.
- Removes duplicate records.
- Fills missing numeric and categorical values using selected strategies.

# Output: Cleaned dataset and cleaning report.

# ***Step 4: Advanced Data Cleaning***

The application performs additional data quality checks.

It:

- Converts suitable data types.
- Identifies invalid numeric values.
- Detects potential outliers using the IQR method.
- Generates detailed quality reports.

# Output: Advanced cleaned dataset and validation reports.

# Note: Outliers are identified and reported; they are not automatically removed.

# ***Step 5: Business KPI Generation***

The application analyzes available business-related columns and calculates relevant KPIs.

Examples:

- Total Revenue
- Total Orders
- Average Order Value
- Unique Customers
- Total Quantity
- Average Unit Price

It also analyzes product performance and sales trends when the required columns are available.

# Output: Business KPI summary and performance insights.

# ***Step 6: Interactive Dashboard***

The application transforms the analyzed dataset into interactive visualizations.

Users can:

- Select numerical metrics.
- Choose date and category columns.
- Apply category filters.
- Explore sales trends.
- Analyze product and category performance.
- Download filtered data.

# Output: Interactive business intelligence dashboard.

# ***Step 7: AI-Powered Question Answering***

The user asks questions about the uploaded dataset in natural language.

Example questions:

- What is the total revenue?
- Which product has the highest sales?
- Show the top 5 products.
- What are the sales trends?
- Give me a summary of this dataset.

The AI assistant interprets supported questions, executes validated Pandas operations, and explains the results in simple language.

# Output: Analytical results and AI-generated explanations.

# ***Step 8: Sales Forecasting***

The application uses historical date and sales information to estimate future performance.

Workflow:

1. Select a date column.
2. Select a sales or numerical metric.
3. Choose the forecast period.
4. Aggregate historical data monthly.
5. Train a Linear Regression model.
6. Generate future predictions.
7. Display historical and forecast trends.

# Output: Forecasted sales values, trend visualization, and forecast summary.

# Note: This is a basic trend-based forecasting model. It does not currently account for seasonality, external business factors, or prediction uncertainty.

# ***Technology Stack***

Technology| Purpose
1.Python| Core programming language
2.Pandas| Data manipulation and analysis
3.NumPy| Numerical operations
4.Streamlit| Interactive web application
5.Plotly| Interactive data visualization
6.Scikit-learn| Machine learning and forecasting
7.Ollama| Local AI model integration
8.OpenPyXL| Excel file handling
9.Requests| Communication with Ollama API

# ***Project Structure***

AI_Data_Analyst_Platform/

│
├── app.py
│

├── requirements.txt

│
├── data/
│   ├── raw/
│   └── cleaned/
│

├── modules/

│   ├── __init__.py
│   ├── data_profiler.py
│   ├── data_cleaner.py
│   ├── advanced_cleaner.py
│   ├── kpi_engine.py
│   ├── dashboard_engine.py
│   ├── ai_assistant.py
│   └── forecast_engine.py
│
└── reports/

# ***Installation & Setup***

Prerequisites

- Python 3.10 or later
- VS Code
- Git
- Ollama

# Step 1: Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL

cd AI_Data_Analyst_Platform

# Step 2: Create a Virtual Environment

python -m venv venv

Activate it on Windows:

venv\Scripts\activate

# Step 3: Install Dependencies

pip install -r requirements.txt

If you do not have a requirements file yet, install:

pip install streamlit pandas numpy plotly openpyxl scikit-learn requests

# Step 4: Set Up Ollama

Install Ollama and download the model:

ollama pull llama3.2:3b

Start Ollama if it is not already running:

ollama serve

The AI assistant uses the local Ollama API at:

http://localhost:11434/api/chat

# Step 5: Run the Application

Open the project directory in VS Code and execute:

streamlit run app.py

The application will open in your browser.

# Example Use Case

Consider an e-commerce sales dataset containing:

- Order ID
- Order Date
- Customer ID
- Product Name
- Category
- Quantity
- Unit Price
- Revenue

# A user uploads this dataset and follows the application workflow:

1. Explores the original sales data.
2. Identifies missing values and duplicate records.
3. Cleans the dataset.
4. Checks invalid values and outliers.
5. Calculates sales KPIs.
6. Creates interactive sales dashboards.
7. Asks the AI assistant which products perform best.
8. Forecasts future sales using historical sales information.

This helps users move from raw sales data to business analysis and trend-based predictions within one application.

# Important Notes & Limitations

- The application supports CSV and Excel datasets.
- KPI generation depends on the availability and detection of relevant columns.
- Data cleaning strategies may need adjustment for specific datasets, especially identifiers such as Customer ID and Order ID.
- Outlier detection identifies potential unusual values; it does not establish that they are errors.
- The AI assistant supports predefined analytical operations rather than unrestricted Python or SQL execution.
- Ollama must be installed and running for AI-powered question answering.
- Forecasting uses Linear Regression and should be treated as an estimate, not a guaranteed prediction.
- Results should be validated before using them for real business decisions.

# Future Enhancements

- Automated data cleaning recommendations.
- More advanced data quality validation rules.
- Support for additional database connections.
- AI-generated dashboard recommendations.
- Advanced forecasting models with seasonality.
- Automated PDF and Excel business reports.
- User authentication and deployment.
- Larger dataset optimization.

# Project Objective

The main objective of this project is to build an intelligent, automated analytics platform that reduces manual data preparation efforts and helps users understand datasets, monitor data quality, generate business insights, and explore future trends through AI and machine learning.

# ***Author***
# ***Swarup Bhosale***

Swarup Bhosale

BCA Graduate | Aspiring Data Analyst / Data Scientist

Skills: Python, SQL, Excel, Power BI, Pandas, NumPy, Plotly, Machine Learning and Data Analytics.
