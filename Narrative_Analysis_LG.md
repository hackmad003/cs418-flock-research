# Main Findings (Narrative Analysis)

**Author:** Alexandra Golley  
**Notebook:** `notebooks/EDA_LG.ipynb`

## Research Focus

This analysis explores the geographic relationship between mapped Flock Safety automated license plate reader (ALPR) cameras and reported crime in Chicago. The main goal is to examine whether areas with more mapped Flock cameras also tend to have more reported crimes.

The analysis uses a current snapshot of mapped camera locations and Chicago crime records from 2017 and 2026. The camera-to-crime spatial comparison uses 2026 year-to-date crime records. Because the camera dataset does not include historical installation dates or locations, it cannot establish where cameras were located in 2017.

## Main Findings

- Flock camera locations show some geographic overlap with areas of higher reported crime in Chicago, but the overlap is not consistent.
- Areas with more mapped Flock cameras do not consistently have higher reported-crime counts across geographic grid cells.
- Reported crime occurs in areas both with and without matched Flock camera records, although the available data cannot confirm that areas without mapped cameras have no cameras.
- The relationship between camera placement and reported crime from 2017 to 2026 cannot be determined because historical camera-location data is unavailable.

Together, these findings suggest that Flock cameras and reported crime have some geographic overlap, but the exploratory analysis does not show a strong or consistent relationship between camera counts and reported-crime counts. The results are descriptive and do not establish whether cameras affect crime or whether crime levels influence camera placement. The analysis is also limited by the completeness of mapped camera records, the use of police-reported crime data, and the partial-year coverage of the 2026 dataset.

---

## Finding 1: Flock camera locations show some geographic overlap with areas of higher reported crime, but the overlap is not consistent.

**Research question:** What is the relationship between the geographic distribution of Flock cameras and reported crime in Chicago?

### Evidence

The notebook plotted 2026 reported-crime coordinates and Chicago Flock camera coordinates on the same geographic map. The visual comparison shows some overlap between camera locations and areas with higher concentrations of reported crime. However, many cameras also appear outside the densest visible crime clusters.

The 2026 crime file contains **167,474 reported-crime records** and includes incidents through September 20, 2026. It therefore represents a partial year.

### Figure 1: Geographic Distribution of Flock Cameras and Reported Crime

![Geographic Distribution of Flock Cameras and Reported Crime](figures/figure1_camera_crime_map.png)

**Figure 1.** Geographic distribution of mapped Flock cameras and reported crime in Chicago during 2026.

### Interpretation

The map suggests that some Flock cameras are located in areas where reported crime is more concentrated. However, the overlap is incomplete. Some cameras are outside the densest visible crime clusters, and reported crime also appears in areas without visible Flock camera points.

This is a descriptive visual observation. It does not establish that cameras were installed because of crime or that cameras caused crime to increase or decrease.

### Alternative Explanations and Checks

- **Incomplete camera records:** The ALPR dataset comes from mapped OpenStreetMap records, so some cameras may be missing or inaccurately labeled.  
  **Check:** Inspect the camera records for missing values, invalid coordinates, and the Flock classification. The notebook found no null values in the inspected camera columns and valid latitude and longitude ranges.

- **Incomplete crime-location data:** Crime records without usable coordinates cannot appear on the map.  
  **Check:** Review missing geographic fields. The 2026 dataset inspection found 304 records with missing geographic coordinate fields.

- **Geographic filtering:** The Chicago camera subset uses a bounding box rather than the official city boundary.  
  **Check:** Document the geographic filtering method and recognize that the selected area may include locations outside Chicago or omit locations near the boundary.

---

## Finding 2: Geographic areas with more Flock cameras do not consistently have more reported crime.

**Research question:** Are areas with more Flock cameras associated with higher or lower levels of reported crime?

### Evidence

The notebook grouped camera and crime records into geographic grid cells using a grid size of `0.02` degrees.

The analysis:
- Grouped crime records by latitude and longitude grid cell.
- Grouped Flock camera records using the same grid calculation.
- Joined the grouped datasets using their grid-cell coordinates.
- Produced a `camera_crime_grid` table containing **206 geographic cells**.
- Plotted the number of Flock cameras against the number of reported crimes in each cell.

The scatter plot shows a weak and inconsistent visual relationship. Cells with few or no mapped Flock cameras still have a wide range of reported-crime counts, including some of the highest counts. There is no clear upward or downward trend as camera counts increase.

### Figure 2: Flock Camera Counts vs. Reported Crime Counts
![Flock Camera Counts vs. Reported Crime](figures/figure2_camera_crime_scatter.png)

**Figure 2.** Relationship between mapped Flock camera counts and reported-crime records across geographic grid cells.

### Interpretation

The grid-level comparison does not support the idea that areas with more Flock cameras consistently have more reported crimes. Some areas with few or no mapped Flock cameras have high reported-crime counts.

The notebook does not calculate a correlation coefficient or fit a statistical model. Therefore, this finding is based on visual evidence and should not be interpreted as a quantified measure of association or statistical significance.

### Alternative Explanations and Checks

- **Population density and activity:** Areas with more people, businesses, or traffic may have more reported crime regardless of camera counts.  
  **Check:** A future analysis could incorporate population density, traffic volume, or land-use data to see whether the pattern changes after accounting for these factors.

- **Grid size:** The `0.02`-degree grid is an exploratory geographic grouping and does not represent a fixed physical distance.  
  **Check:** Repeat the comparison using alternative grid sizes to determine whether the visual pattern changes.

- **Unequal camera and crime coverage:** The camera dataset may not contain every installed camera, and the grid join starts from the crime-grid table.  
  **Check:** Review how the left join handles unmatched records. Cells with crime but no matched camera record receive a camera count of zero, while camera-only cells are not included.

---

## Finding 3: Reported crime occurs in areas both with and without matched Flock camera records.

**Research question:** How do crime patterns in areas with Flock cameras compare with patterns in areas without them?

### Evidence

The geographic map shows reported crime in areas both with and without visible Flock camera points. The grid-level comparison also shows that some cells with zero matched Flock camera records have high reported-crime counts.

The `camera_crime_grid` table contains **206 geographic cells**. Camera counts were joined to crime-grid records, and missing camera counts were filled with zero.

The notebook visualizes the distribution of reported-crime counts in cells with and without matched Flock camera records using a box plot. However, it does not calculate a statistical test to determine whether the differences between the two groups are significant.

### Figure 3: Reported Crime in Grid Cells With and Without Matched Flock Cameras

![Reported Crime With and Without Flock Cameras](figures/figure3_camera_presence_comparison.png)

**Figure 3.** Comparison of reported-crime counts in geographic grid cells with and without matched Flock camera records.

### Interpretation

The available data shows that reported crime is not limited to areas with mapped Flock cameras. Some grid cells without a matched Flock camera record still have high reported-crime counts.

However, a zero camera count in this analysis means that no Flock camera record matched that grid cell. It does not prove that the area has no physical cameras. Because the camera dataset may be incomplete, the comparison should be interpreted cautiously.

### Alternative Explanations and Checks

- **Missing mapped cameras:** Some areas classified as having zero cameras may contain cameras that are not included in the OpenStreetMap records.  
  **Check:** Review the source's coverage limitations and avoid describing zero matched records as confirmed camera absence.

- **Unequal geographic activity:** Areas with different population levels, traffic patterns, and land uses may have different crime counts.  
  **Check:** A future comparison could normalize crime counts by population or incorporate other measures of activity.

- **Unequal group sizes:** The number of grid cells with cameras may differ from the number without cameras.  
  **Check:** Report the number of cells in each group alongside their crime-count summaries before drawing conclusions about differences between the groups.

---

## Finding 4: The change in the relationship between camera placement and reported crime from 2017 to 2026 cannot be determined using the available data.

**Research question:** How has the relationship between Flock camera locations and reported crime changed between 2017 and 2026?

### Evidence

The notebook includes Chicago crime datasets from 2017 and 2026.

- The 2017 crime dataset contains **269,349 records**.
- The 2026 crime dataset contains **167,474 records** through September 20, 2026.

The notebook describes crime-type patterns in both datasets. However, the ALPR camera dataset is a current snapshot and does not include historical installation dates or historical camera locations.

As a result, the available data cannot establish which cameras were present in Chicago in 2017 or how camera placement changed between the two periods.


### Interpretation

The available data can describe reported-crime patterns in 2017 and 2026, but it cannot determine whether the relationship between camera placement and crime changed over time.

The total record counts should not be directly compared as equivalent annual totals because the 2026 dataset only covers January through September 20. A historical comparison of camera placement would require camera installation dates or historical location records.

### Alternative Explanations and Checks

- **Partial-year coverage:** The 2026 dataset does not include a complete calendar year.  
  **Check:** Compare equivalent time periods, such as January through September 20, if the 2017 data supports the same date range.

- **Changes in reporting and data collection:** Differences in crime totals may reflect changes in reporting, classification, or data collection rather than actual changes in crime.  
  **Check:** Review the dataset descriptions and compare consistent crime categories and time periods.

- **Missing historical camera information:** The current camera snapshot cannot establish historical camera placement.  
  **Check:** Identify whether historical installation records or archived camera-location data are available before attempting a camera-placement comparison over time.

---

## Supporting Crime Analysis

The following analyses provide additional context about reported crime in Chicago. They are useful for understanding the crime datasets but do not directly measure the relationship between camera placement and crime.

### Crime Type Distribution

The 2017 crime dataset contains **269,349 records**. The notebook's crime-type analysis describes theft and battery as prominent categories.

For the 2026 snapshot, the most frequent crime categories include:

| Crime type | Number of records |
|---|---:|
| Theft | 36,122 |
| Battery | 30,875 |
| Criminal damage | 18,368 |
| Assault | 15,194 |
| Motor vehicle theft | 13,211 |

The results show that reported crime is unevenly distributed across categories, with theft and battery accounting for substantial portions of the 2026 records.

### Monthly Reported-Crime Trends

The 2026 monthly summary reports:

| Month | Reported-crime records |
|---|---:|
| January | 17,030 |
| February | 16,542 |
| March | 19,178 |
| April | 19,140 |
| May | 21,143 |
| June | 20,030 |
| July | 21,233 |
| August | 20,715 |
| September | 12,463 |

July has the highest listed monthly count. September is incomplete because the dataset only extends through September 20, 2026.

### Arrest Rates by Crime Type

The notebook calculated the mean of the `Arrest` field for each primary crime type. Selected results include:

| Crime type | Records | Arrest rate |
|---|---:|---:|
| Narcotics | 4,714 | 94.93% |
| Criminal trespass | 3,981 | 33.36% |
| Battery | 30,875 | 19.29% |
| Assault | 15,194 | 13.66% |
| Theft | 36,122 | 8.99% |
| Criminal damage | 18,368 | 4.59% |
| Motor vehicle theft | 13,211 | 3.72% |
| Burglary | 10,004 | 2.83% |
| Deceptive practice | 9,496 | 2.37% |

Arrest rates vary considerably across crime categories. These values describe whether an arrest was indicated in the police report. They are not conviction rates and do not demonstrate that Flock cameras are associated with arrests.

---

## Overall Interpretation

The exploratory analysis finds some geographic overlap between Flock camera locations and reported crime in Chicago. However, the grid-level comparison does not show a strong or consistent relationship between the number of Flock cameras and the number of reported crimes. Areas with few or no matched Flock camera records can still have high reported-crime counts.

The analysis also shows that reported crime varies across crime categories and months. Theft and battery are among the most frequently reported categories in the 2026 snapshot, while arrest rates vary considerably by crime type. These findings provide context for the crime data but do not establish that Flock camera placement is related to a particular crime category or arrest outcome.

The camera dataset is based on mapped locations and does not include installation dates, operational status, or a verified record of every camera. The crime datasets contain police-reported incidents rather than every incident that occurred. The 2026 data also covers only January through September 20, 2026.

Further analysis could calculate a correlation coefficient, compare crime counts across cells with and without matched cameras, examine specific categories such as motor vehicle theft, and test alternative geographic grid sizes. Historical camera-location data would be necessary to evaluate changes in camera placement between 2017 and 2026.

## Limitations

1. **Camera coverage:** The ALPR dataset is based on OpenStreetMap records and may omit cameras or contain inaccurate and outdated labels.
2. **Geographic filter:** The Chicago camera subset uses a bounding box, which is not identical to the official city boundary.
3. **No installation dates:** The camera file does not establish when cameras were installed or whether they were operational during the crime periods.
4. **Reported crime only:** The crime datasets contain police-reported incidents and may reflect differences in reporting and enforcement.
5. **Missing geographic data:** The local 2017 file had 4,413 records with missing geographic coordinate fields; the 2026 file had 304.
6. **Partial 2026 coverage:** The local 2026 snapshot extends through September 20, 2026, not the full calendar year.
7. **Grid choices:** The `0.02`-degree grid is an exploratory geographic grouping, not a fixed-distance or administrative boundary.
8. **No statistical test of association:** The notebook interprets the scatter plot visually but does not calculate a correlation coefficient or fit a model.
9. **No causal inference:** Spatial overlap or association does not demonstrate that cameras cause crime to increase or decrease, or that crime levels caused cameras to be installed.

## Reproducibility

The analysis is in `notebooks/EDA_LG.ipynb` and uses Polars for data manipulation and Matplotlib for visualizations.

The notebook loads:

- `data/raw/alpr_cameras.csv`
- `data/raw/chicago_crime_2017.csv`
- `data/raw/chicago_crime_2026.csv`

The grid-level comparison uses a grid size of `0.02` degrees, groups crime and Flock camera records by calculated latitude and longitude grid coordinates, and left-joins camera counts to the crime-grid table.
