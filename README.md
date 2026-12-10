# Palmer Penguins Analysis

This project explores the Palmer Penguins dataset for the CIS 215 capstone.

## Analysis question

How does body mass differ by penguin species and sex?

## Data quality and analysis sample

The dataset contains 344 penguins and 7 columns. Species and island have no missing values. Each measurement column—bill length, bill depth, flipper length, and body mass—has 2 missing values. The same 2 records are missing all four measurements and sex. Sex is missing for 11 records total.

The body-mass comparison uses 333 records with recorded sex and body mass. The 11 records without recorded sex are excluded, including the 2 that also lack body-mass measurements. The original CSV remains unchanged, and missing values were not replaced with zero.

## Key findings

- In this dataset, males had a higher average body mass than females in all three species.
- The largest mean difference was for Gentoo penguins (about 805 g); the smallest was for Chinstrap penguins (about 412 g).
- Group sizes ranged from 34 to 73 penguins.

## Charts

![Average body mass by species and sex](output/figures/average_body_mass_by_species_and_sex.png)

![Body mass distribution by species and sex](output/figures/body_mass_distribution_by_species_and_sex.png)

![Sample size by species and sex](output/figures/sample_size_by_species_and_sex.png)


## Project contents

- `data/raw/` contains the original dataset.
- `notebooks/analysis.ipynb` contains the data exploration and analysis.
- `output/figures/` contains the three generated charts.

## Tool Assistance

ChatGPT, GPT-6 Luna (High), helped me troubleshoot Jupyter and develop code for data cleaning, grouped summaries, and visualizations. I ran the notebook and reviewed the outputs. A classmate also suggested ways to improve the project’s organization and clarity.