# World Happiness Report 2021: Exploratory Data Visualization

An exploratory data analysis of the 2021 World Happiness Report, covering 149 countries and the seven core factors behind self-reported well-being: GDP per capita, social support, healthy life expectancy, freedom to make life choices, generosity, and perceptions of corruption.

## Key findings

- **Wealth and happiness are strongly correlated.** The GDP-per-capita vs. happiness scatter plot shows a clear positive trend: wealthy countries like Finland, Switzerland, and Luxembourg cluster in the high-income, high-happiness region, while lower-income regions such as Sub-Saharan Africa and South Asia cluster toward the bottom.
- **Social support is the single strongest correlate of happiness**, ahead of GDP, life expectancy, and freedom, based on the correlation heatmap across all seven factors.
- **Western Europe leads all regions** in average happiness score, home to 4 of the global top 5 (Finland, Denmark, Switzerland, Iceland). North America, Australia, and New Zealand follow closely behind.
- **Social support varies sharply by region.** Western Europe, North America, and ANZ show consistently high social support with low variance, while South Asia and Sub-Saharan Africa show both the lowest levels and the widest spread across countries.

## Visualizations

![Correlation heatmap of happiness factors](images/correlationheatmapofhappiness2021.png)

![GDP per capita vs happiness relationship](images/relationshipbetweengdppercapitaandhappiness2021.png)

The notebook also produces: a bar chart of mean happiness by world region, top 10 and bottom 10 happiest countries, and a boxplot of social support distribution by region.

## Dataset

`data/2021.csv`, the 2021 edition of the World Happiness Report (Ladder score plus explanatory factors for 149 countries). The raw dataset has 20 columns; the analysis narrows this to 9 interpretable variables (happiness score plus 8 explanatory factors) after an initial data quality check confirmed no missing values.

## Reproducing this

```bash
pip install -r requirements.txt
```

Open `world_happiness_2021.ipynb` and run all cells top to bottom.

## Tech stack

Python, pandas, seaborn, matplotlib

## Author

Selim Doumet, BSc Mathematics (Data Science option), Université Saint-Joseph de Beyrouth
