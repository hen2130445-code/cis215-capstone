# Palmer Penguins: Body Mass by Species and Sex

This project analyzes the Palmer Penguins dataset, measurements of 344 adult penguins from three islands near Palmer Station, Antarctica, to compare body mass across species and between males and females. It is written for anyone curious about how much penguin size varies and for readers who want to see a complete, reproducible analysis workflow. It also shows how missing data and the way the penguins were sampled can affect the conclusions.

## Analysis Question

How does body mass differ by penguin species and sex?

## Data Sources

* **Palmer Penguins**: collected by Dr. Kristen Gorman with the Palmer Station Antarctica LTER and released by Horst, Hill, and Gorman (2020) in the `palmerpenguins` package, accessed December 1, 2026 from the CIS 215 course data pack. https://allisonhorst.github.io/palmerpenguins/. License: CC0 (public domain).

See `data/README.md` for the full data description and its limits.

## How to Run This Project

1. Clone or download this repository.
2. Install the packages: `pip install -r requirements.txt`
3. Open `notebooks/analysis.ipynb` in JupyterLab.
4. Choose **Kernel > Restart Kernel and Run All Cells**.

## Key Findings

* Males weighed more than females on average in all three species.
* Gentoo penguins showed the largest gap: males averaged 5,484.8 g and females 4,679.7 g, a difference of about 805 g.
* The gap was about 675 g for Adelies and about 412 g for Chinstraps, the smallest of the three.
* Sex was missing for 11 of 344 penguins, most often Adelies on Torgersen island (5 of 52, 9.6%), so those penguins are left out of the comparison.

## Charts

![Average body mass by species and sex](output/figures/average_body_mass_by_species_and_sex.png)

![Body mass distribution by species and sex](output/figures/body_mass_distribution_by_species_and_sex.png)

![Sample size by species and sex](output/figures/sample_size_by_species_and_sex.png)

## Limitations and Future Work

* Each species was measured on certain islands only (Gentoos only on Biscoe, Chinstraps only on Dream), so some differences between species may come from the island and not the species.
* The data covers three species from 2007 to 2009 and shows patterns, not causes.
* With more time, I would compare Adelies across their three islands, add the year of collection, and use a statistical test to check whether the male and female differences are significant.

## Project Structure


    cis215-capstone/
    ├── data/
    │   ├── raw/              # Original data, never edited
    │   └── README.md         # Data sources and limits
    ├── notebooks/
    │   └── analysis.ipynb    # The full analysis
    ├── output/
    │   └── figures/          # Saved charts
    ├── requirements.txt
    └── README.md

## Tool Assistance

ChatGPT, GPT-6 Luna (High), helped me troubleshoot Jupyter and develop code for data cleaning, grouped summaries, and visualizations. I ran the notebook and reviewed the outputs. A classmate also suggested ways to improve the project's organization and clarity.

Claude, Claude Opus 5.5, helped me find and fix gaps in my project against the final checklist, wrote the missing-sex check code, drafted my README and data README, and helped me word my missing-sex interpretation. I ran every step, checked the outputs, and made each commit myself.

## Author

Hensly Fonjah, December 2026. Built for CIS215 Foundations of Data Analytics at Phoenix College.
