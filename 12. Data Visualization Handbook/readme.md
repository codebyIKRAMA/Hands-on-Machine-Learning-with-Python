## Data Visualization Handbook (Matplotlib and Seaborn)

A self-study reference for students of the *Introduction to Machine Learning in Python* short course. It is not taught in class: students browse it to find the chart they need and copy the code.

`Data_Visualization_Handbook.ipynb` is saved **with all outputs**, so every chart is visible without running anything.

### What is inside (about 120 charts)
1. Which chart should I use? (a chooser table and simple rules)
2. Setup and example datasets (seaborn: `tips`, `penguins`, `flights`, `titanic`, `healthexp`, `dowjones`)
3. Basics: title, labels, size, legend, saving, Matplotlib vs. Seaborn vs. pandas `.plot`
4. Comparing categories: bar, horizontal, sorted, grouped, stacked, count, point, lollipop
5. Parts of a whole: pie, donut, exploded pie, 100% stacked bar, treemap
6. One variable: histogram, bins, KDE, box, violin, strip, rug, ECDF, boxen
7. Groups: box/violin by group, split violin, swarm, overlapping and stacked histograms, displot, catplot
8. Two numbers: scatter, hue/style, bubble, regression, lmplot, residuals, joint, hexbin, 2D histogram, contour, pair plot
9. Time: line, multiple lines, area, stacked area, step, real dates
10. Tables: heatmap, annotated heatmap, correlation heatmap, crosstab heatmap, cluster map
11. Many charts: subplots, `fig, axes` grid, facets (`col=`, `row=`)
12. Special: error bars, radar, population pyramid, Gantt timeline, 3D scatter, 3D surface, contour
13. Maps: latitude/longitude scatter (Bangladesh cities), world map, choropleth (population, GDP per person, income group), one continent, one country with cities, world bubble map, joining your own data to a map
14. Customising: fonts, colours, line styles, axis limits, rotated labels, legend, annotations, reference lines, log scale, styles, slide/poster text size
15. Quick reference table

### Requirements
- Internet the first time (seaborn datasets and map files are downloaded).
- `geopandas` for Part 13 (already in Google Colab) and `squarify` for the treemap (in Colab: `!pip install squarify`). On your own computer: `pip install geopandas squarify`.
- Map data: Natural Earth (public domain), loaded from https://github.com/nvkelso/natural-earth-vector.

Tested with pandas 2.2 and pandas 3.0: runs top to bottom without errors or warnings.
