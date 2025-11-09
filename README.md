# Solar Energy Potential Prediction (NASA POWER Dataset)

A comprehensive data analysis project for predicting and analyzing solar energy potential using NASA POWER dataset. This project processes climatology data, performs statistical analysis, regression modeling, and clustering to deliver actionable insights for renewable infrastructure planning.

## Overview

This project analyzes NASA POWER climatology data to predict and classify regional solar energy potential. The analysis includes data preprocessing, correlation analysis, multiple linear regression, ANOVA, and both k-means and hierarchical clustering to identify patterns and regional classifications.

## Project Structure

```
Solar-Energy-Prediction/
├── README.md
├── requirements.txt
├── .gitignore
├── scripts/
│   └── term_project.R          # Main R analysis script
└── docs/
    └── [documentation].pdf     # Project documentation (if available)
```

## Key Features

- **Data Processing**: Merges azimuth and horizon climatology data from NASA POWER
- **Statistical Analysis**: Correlation analysis, summary statistics, and visualizations
- **Regression Modeling**: Multiple linear regression for solar potential prediction
- **ANOVA Analysis**: Time-based variance analysis
- **Clustering**: Both k-means and hierarchical clustering for regional classification
- **Data Visualization**: Comprehensive visualizations using ggplot2

## Technologies Used

- **R**: Core programming language
- **dplyr**: Data manipulation and transformation
- **tidyr**: Data tidying
- **ggplot2**: Data visualization
- **reshape2**: Data reshaping for correlation heatmaps
- **car**: Regression diagnostics

## Installation

1. Clone the repository:
```bash
git clone https://github.com/aryamanjalali/solar-energy-prediction.git
cd solar-energy-prediction
```

2. Install R dependencies:
```bash
Rscript -e "install.packages(c('dplyr', 'tidyr', 'ggplot2', 'reshape2', 'car'))"
```

Or install from requirements.txt (if using renv):
```bash
Rscript -e "renv::restore()"
```

## Usage

1. Ensure you have the NASA POWER data files:
   - `power_901_climatology_azimuth_utc.csv`
   - `power_901_climatology_horizon_utc.csv`

2. Update the file paths in `scripts/term_project.R` to point to your data files

3. Run the analysis:
```bash
Rscript scripts/term_project.R
```

## Analysis Pipeline

1. **Data Loading & Merging**: Loads azimuth and horizon data, merges by location and time
2. **Data Cleaning**: Removes missing values and scales features
3. **Sampling**: Random sampling for analysis (1000 samples)
4. **Summary Statistics**: Descriptive statistics for all variables
5. **Correlation Analysis**: Correlation matrix and heatmap visualization
6. **Regression Analysis**: Multiple linear regression modeling
7. **ANOVA**: Time-based variance analysis
8. **Clustering**: K-means and hierarchical clustering for regional classification
9. **Visualization**: Geographic clustering visualization

## Output Files

The script generates several output files:
- `cleaned_data.csv`: Cleaned and merged dataset
- `sampled_cleaned_data.csv`: Sampled dataset for analysis
- `correlation_matrix.csv`: Correlation matrix
- `regression_results.csv`: Regression coefficients
- `anova_results.csv`: ANOVA results
- `sampled_data_with_clusters.csv`: Data with cluster assignments
- `final_sampled_data.csv`: Final processed dataset

## Results

- **Data Processing**: Successfully processed NASA POWER climatology data
- **Clustering**: Identified regional patterns in solar energy potential
- **Regression**: Built predictive models for solar potential
- **Visualization**: Generated comprehensive visualizations for analysis

## Author

**Aryaman Jalali**
- GitHub: [@aryamanjalali](https://github.com/aryamanjalali)
- LinkedIn: [aryamanjalali](https://www.linkedin.com/in/aryamanjalali/)
- Email: aryamanj@bu.edu

## License

This project is for educational and research purposes.

## Acknowledgments

- NASA POWER for providing the climatology dataset
- R community for excellent data analysis packages

