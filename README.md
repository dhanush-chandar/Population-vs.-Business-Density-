Population vs. Business Density: A Toronto Neighbourhood Analysis

Overview

This project compares population change (2016-2021 Census) against current
active business licenses across three Toronto neighbourhoods: Junction Area,
Trinity-Bellwoods, and Yonge-Eglinton. The goal was to identify whether
business density has kept pace with population growth at the neighbourhood
level, using a lightweight version of the geodemographic analysis approach
used by location intelligence firms like Environics Analytics.

Key Finding

Yonge-Eglinton was the only one of the three neighbourhoods to grow in
population between 2016 and 2021 (11,817 to 12,410, +5.0%). Both Junction
Area and Trinity-Bellwoods saw population decline over the same period.
Despite being the only growing neighbourhood, Yonge-Eglinton has the fewest
active businesses per resident (32.32 residents per business, compared to
22.84-26.94 in the other two areas) and the smallest average household size
(2.1 persons per household). This points to a potential gap between rising
local demand and current business density in the area.

Data Sources

- City of Toronto Open Data: Neighbourhood Profiles (2016 and 2021 Census)
  https://open.toronto.ca/dataset/neighbourhood-profiles/
- City of Toronto Open Data: Business Licences
- Statistics Canada Census geography, mapped to postal Forward Sortation
  Areas (FSA) for neighbourhood-level joins

Methodology

Population and household data was pulled from the City of Toronto's
Neighbourhood Profiles dataset for both the 2016 and 2021 Census. Business
license data was filtered by postal FSA and mapped to the corresponding
neighbourhood using verified FSA-to-neighbourhood matches:

  Junction Area          - M6N
  Trinity-Bellwoods       - M6J
  Yonge-Eglinton          - M4P, M4R

Two additional neighbourhoods originally considered (Fort York-Liberty
Village and Church-Wellesley) were dropped from the analysis. Their 2016
Census equivalents ("Niagara" and "Church-Yonge Corridor" under the prior
140-neighbourhood model) do not map cleanly to a single 2021 neighbourhood,
since the city's boundary model was redrawn between Census years. Comparing
those areas across years would have overstated or understated real
population change due to the boundary redraw rather than reflecting actual
growth or decline. Only neighbourhoods with a confirmed one-to-one boundary
match across both Census years were included in the final analysis.

A household median income metric was also considered but excluded, as the
2016 dataset returned null values for household-level median income across
all three selected neighbourhoods, likely due to Statistics Canada data
suppression at this geographic level.

Business license data reflects currently active licenses only, and is not
tied to a specific year. It represents a present-day snapshot, not a 2016 or
2021 historical count.

Limitations

- Sample size is limited to three neighbourhoods, chosen for their
  recognizability and clean data matches rather than random or
  representative sampling.
- FSA boundaries and City of Toronto neighbourhood boundaries do not align
  perfectly. Business counts by neighbourhood are a reasonable
  approximation, not an exact match.
- Business license data represents currently active licenses, so it cannot
  be directly compared to the 2016 or 2021 population snapshots on a
  like-for-like time basis.

Tools Used

Power Query for data cleaning, transformation, and appending; Power BI for
data modeling and visualization.

Author

Dhanush Chandar Sivakumar
