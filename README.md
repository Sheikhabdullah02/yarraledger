# Yarraledger: Melbourne house prices analysed

What drives house prices in Melbourne, and which patterns survive a closer look? This notebook cleans 34,857 property sales from 2016 to 2018 and tests each finding before trusting it.

![Price by property type](figures/price-by-type.png)

## What I found

- **Property type is the clearest pattern.** The median house sold for $1,015,000, a townhouse for $850,000 and a unit for $580,000.
- **Distance from the city matters for houses only.** The correlation with price is -0.50 for houses, but almost zero for townhouses (-0.07) and units (-0.01).
- **The 2017 price drop is partly an illusion.** The median house price falls from about $1.23M to $933k, but the houses sold were also farther out: about 13 km from the centre instead of 9 km.

![Median price by quarter](figures/price-over-time.png)

## How it works

1. **Audit:** check types, missing values, duplicates and impossible values, such as a building dated 1196.
2. **Clean:** log each decision and its reason. 27,247 sales with a price remain, and no price is invented.
3. **Explore:** compare type, region, time, rooms and distance, using medians because prices are very skewed.
4. **Challenge:** repeat key results with other measures, without extreme prices, and within each property type.

## What's here

| Path | Contents |
|---|---|
| [`yarraledger.ipynb`](yarraledger.ipynb) | The full analysis with its results. It opens directly on GitHub. |
| [`figures/`](figures) | The seven charts |
| `requirements.txt` | Python packages |

## Run it

Get the [Melbourne Housing Market dataset](https://www.kaggle.com/datasets/anthonypino/melbourne-housing-market) by Tony Pino from Kaggle. The notebook expects a 12-column extract saved as `data/melbourne_data.csv`, so the full download may need its extra columns removed.

```bash
pip install -r requirements.txt
```

```bash
jupyter notebook yarraledger.ipynb
```

## Limits

22% of sales have no price, and that is more common in some regions. The data has no addresses, so repeated rows can't be confirmed as duplicates. The analysis describes patterns; it doesn't prove causes.
