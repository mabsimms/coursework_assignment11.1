## Used Car Price Analysis

### Findings and Recommendations

The following recommendations are drawn from an analysis of 280,000+ used car listings.  The model identifies which vehicle attributes are most strongly associated with higher or lower market prices, informing acquisition and stocking decisions.

 [View full analysis notebook](./analyze-used-car-prices.ipynb)

### What Drives Used Car Prices

#### Age is the dominant factor - by a wide margin

Vehicle age has the single largest effect on price of any attribute from the dataset, approximately 4.5x more impactful than mileage.  A newer vehicle commands a premium regardless of other attributes.  **Prioritize newer vehicles over all other acquisition criteria**.

#### High Value Segments to Prioritize

| Attribute           | Finding                                                             |
| ------------------- | ------------------------------------------------------------------- |
| Body type           | Pickups and trucks consistently price above all other body types    |
| Fuel type           | Diesel vehicles command a premium over gasoline                     |
| Engine              | Larger engines (V6, V8) are associated with higher prices           | 
| Drive type          | Rear-wheel drive correlates with higher prices (trucks, performance vehicles) |
| Brand               | Toyota, Lexus, and Porsche retain value above market average        |
| Condition           | Better condition vehicles price higher                              |

#### Lower Value Segments to Avoid

| Attribute           | Finding                                                             |
| ------------------- | ------------------------------------------------------------------- |
| Body type           | Sedans are the lowest-value segment                                 |
| Drive type          | Front-wheel drive correlates with lower prices (economy/commuter)   |
| Fuel type           | Gasoline is the commodity baseline, diesel commands higher prices | 
| Brand               | Kia, Hyundai, Chrysler, Dodge and Nissan price below market average |

#### Acquisition Guidance

**Stock more of:**
- Recent year (low age) pickup trucks and work trucks, especially diesel and rear-wheel drive
- Toyota, Lexus inventory across body types
- Larger engine vehicles (V6/V8) in good or better condition

**Stock less of:**
- Older sedans with front-wheel drive, particularly gasoline vehicles from Kia, Hyundai, or Chrysler 

**Pricing considerations:**
- Age should be the primary anchor for pricing; weigh more heavily than mileage
- Mileage still matters, but a newer high-mileage vehicle may outprice an older low-mileage vehicle

### Caveats

These findings reflect national listing price patterns.  Local market demand, seasonal variations and specific model trims (e.g. Toyota Corolla vs. Toyota Crown) are not captured.  Use these as directional guidance.

### Next Steps

- **Validate against real acquisitions**; apply the model to the dealership's own past purchases and compare predicted vs. actual resale prices before operationalizing the recommendations.

- **Collect actual sale prices**; the dataset reflects listing prices, which may differ from final purchase prices.  Sale price data would produce more actionable acquisition guidance.

- **Recover model level detail**; the `model` data column was unusable as-is, but trim level details drive significant price variance and customer demand.  A cleaned vehicle model dataset leveraging VIN decoding could improve precision.

- **Add regional pricing**; state was dropped from the analysis.  Aggregating to a multi-state region would reintroduce the geographic signal.
