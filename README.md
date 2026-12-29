UBER RIDE DATA ANALYSIS

PROJECT OVERVIEW
An exploratory data analysis project examining 150,000 Uber ride booking records from the Delhi NCR region to identify booking patterns, revenue trends, customer behaviour, cancellation patterns, and operational inefficiencies. The project follows a structured data analytics pipeline, transforming raw booking data into actionable business insights using Python.

PROJECT OBJECTIVES
• Analyse ride booking patterns and peak demand hours.
• Evaluate revenue trends across vehicle categories.
• Investigate customer and driver cancellation behaviour.
• Identify high-demand pickup locations and popular routes.
• Analyse customer spending and ride frequency.
• Evaluate driver and customer ratings.
• Identify potential areas for operational improvement.

TECH STACK
• Python: Programming
• Pandas: Data manipulation and cleaning
• NumPy: Numerical analysis
• Matplotlib: Data visualization
• Seaborn: Statistical visualization
• Jupyter Notebook: Interactive data analysis
• Git & GitHub: Version control

DATASET
• Source: Kaggle
• Dataset: Uber Ride Analytics Dashboard
• Records: 150,000
• Original Features: 21
• Region: Delhi NCR
• Dataset Link: https://www.kaggle.com/datasets/yashdevladdha/uber-ride-analytics-dashboard

PROJECT STRUCTURE
uber_data_analysis/
data/
processed/
ncr_ride_bookings.csv
cleaned_ride_bookings.csv
notebooks/
01_data_understanding.ipynb
02_data_cleaning.ipynb
03_eda.ipynb
requirements.txt
.gitignore
README.md

ANALYSIS WORKFLOW

1. Data Understanding
   • Dataset inspection
   • Descriptive statistics
   • Missing value identification
   • Duplicate record analysis
   • Data type inspection
2. Data Cleaning and Feature Engineering
   • Column name standardization
   • Missing value treatment
   • Booking identifier cleaning
   • Date and time transformation
   • Temporal feature extraction
   • Booking status indicators
3. Exploratory Data Analysis
   • Business KPI analysis
   • Booking status distribution
   • Monthly and hourly demand analysis
   • Weekday and weekend comparison
   • Revenue and vehicle performance analysis
   • Payment method analysis
   • Cancellation and operational analysis
   • Pickup and drop location analysis
   • Customer segmentation
   • Correlation analysis

KEY FINDINGS
Based on the booking status distribution:
• Completed: 62%
• Driver Cancelled: 18%
• Customer Cancelled: 7%
• No Driver Found: 7%
• Incomplete: 6%
Driver cancellations represent the largest category of unsuccessful bookings, highlighting a potential area for operational improvement.

BUSINESS APPLICATIONS
• Data-driven driver allocation
• Peak-hour demand management
• Customer retention strategies
• Cancellation reduction
• Vehicle category performance evaluation
• Revenue trend monitoring

LIMITATIONS
• Revenue represents completed booking value rather than actual company earnings or profit.
• Repeated booking identifiers are retained as separate records because their underlying cause cannot be verified.
• Customer segmentation thresholds are analyst-defined.
• Findings are specific to the supplied dataset.

GETTING STARTED

1. Clone the repository:
   git clone https://github.com/sarthakdebnath/uber-ride-data-analysis.git
   cd uber-ride-data-analysis
2. Install dependencies:
   pip install -r requirements.txt
3. Download the original dataset from Kaggle if it is not included in the repository and place it inside the data/ directory.
4. Launch Jupyter Notebook:
   jupyter notebook
5. Execute the notebooks in numerical order.

AUTHOR
Sarthak Debnath
B.Tech Computer Science and Engineering (Data Science)
VIT Chennai
GitHub: https://github.com/sarthakdebnath
LinkedIn: https://www.linkedin.com/in/sarthakdebnath/
