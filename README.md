# World Happiness PCA
 
A quick exploration of the World Happiness Report data — mostly me poking at what actually separates "happy" countries from each other, using PCA.
 
## What's in here
 
I started by cleaning up the raw `happy.csv` (renamed the messy column names, checked for dupes/NaNs), then hand-built a country → region mapping since the dataset doesn't come with one. After a quick GDP vs. happiness scatter to get a feel for the data, I ran PCA on the numeric features to see if the "ingredients" of happiness collapse into a few main dimensions.
 
Turns out they do, and they're pretty interpretable:
 
- **PC1** looks like a wealth/health axis — GDP, life expectancy, and social support all load onto it together.
- **PC2** looks more like a "social trust" axis — generosity, freedom, and (low) corruption.
From there I dug into which countries sit where on these two axes, and whether regions cluster together at all.
 
## A few things that stood out
 
- Singapore ranks high on PC1 (wealth/health) but is only mid-pack on happiness — money isn't everything.
- Myanmar, Somalia, and Rwanda score high on PC2 (generosity/freedom) but low happiness overall — same story in reverse.
- New Zealand does well on both axes, and that combo is what actually correlates with being near the top of the happiness rankings.
## Running it
 
Needs: `pandas`, `numpy`, `seaborn`, `matplotlib`, `statsmodels`, `scikit-learn`, `pca`
