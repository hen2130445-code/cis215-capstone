# Data Sources

## penguins.csv

* **Source:** Palmer Penguins dataset, collected by Dr. Kristen Gorman with the Palmer Station, Antarctica Long Term Ecological Research (LTER) program, and released in the `palmerpenguins` package by Horst, Hill, and Gorman (2020): https://allisonhorst.github.io/palmerpenguins/. Original study: Gorman, Williams, and Fraser (2014), *PLoS ONE* 9(3): e90081. I copied the file from the CIS 215 course data pack.
* **Date accessed:** December 1, 2026.
* **Description:** One row is one adult penguin measured near its nest. 344 rows and 7 columns, collected on three islands in the Palmer Archipelago from 2007 to 2009.
* **License or terms:** CC0 (public domain) under the Palmer Station LTER data policy.

### Columns Used in This Analysis

| Column | Type | Meaning |
|--------|------|---------|
| species | text | Adelie, Chinstrap, or Gentoo |
| island | text | Biscoe, Dream, or Torgersen |
| body_mass_g | number | Body mass in grams |
| sex | text | MALE or FEMALE |

The bill and flipper columns are in the file but not used in this analysis.

### Limitations

* Covers only three species on three islands from 2007 to 2009, so results may not describe other penguin populations or later years.
* Each measurement column (bill length, bill depth, flipper length, body mass) has 2 missing values, from the same 2 penguins.
* `sex` is missing for 11 of 344 penguins (3.2%). The gaps are uneven: 5 of 52 Adelies on Torgersen (9.6%), 1 of 56 Adelies on Dream, 5 of 124 Gentoos, and 0 Chinstraps.
* Species and island overlap: Gentoos were only sampled on Biscoe and Chinstraps only on Dream, so species and island effects cannot be fully separated.
* The file has no year or sampling-method columns, so collection details come from the source documentation, not the data.

### Ethics Review

* **Personal information:** None. Every row is a penguin; no column identifies a person, and the researchers are named only as the source.
* **Consent:** Human consent does not apply. The data was collected under the Palmer Station LTER research program and released publicly under CC0, which allows this use.
* **Who is missing:** Penguins whose sex was not recorded (most often Adelies on Torgersen), penguins away from the study nests, and all other species and colonies. The 11 penguins without a recorded sex are left out of the species-and-sex comparison.
