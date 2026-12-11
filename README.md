# gacha-monetization
Do gacha games targeting female players monetize more intensively?
# Do Gacha Games Targeting Female Players Monetize More Intensively?

## Research question
It is often claimed that female players spend more on gacha games. This project
asks whether games designed for female audiences (e.g., otome games) earn more
revenue per download than games aimed at male or mixed audiences.

## Data (in progress)
- Unit of analysis: game (~30 gacha games)
- Sources: publicly reported estimates from Sensor Tower and AppMagic
- Variables: lifetime revenue, downloads, revenue per download (RPD),
  months since launch, revenue share by market (China / US / Japan),
  genre, target audience
- Every data point is recorded with its source link in `data/games.csv`

## Methods (planned)
1. Descriptive statistics and plots of RPD by target audience
2. Regression of RPD on target audience, controlling for months since launch
   and market composition
3. Principal component analysis (PCA) of standardized game characteristics

## Limitations

## Tools
R (tidyverse, ggplot2)
