# Is Gas Expensive or Cheap? A Global Analysis of Fuel, Income, and Consumption 🌍⛽

> **A data project exploring why gas prices are wildly different across the world, how your paycheck affects what you pay at the pump, and how a data analyst catches and fixes sneaky errors.**

---

## 📌 Project Overview

Have you ever wondered why gas costs a fortune in some countries but is cheaper than water in others? Is it because those countries are rich, or is something else going on under the hood?

This project looks at data from over 150 countries to understand how retail fuel prices relate to real-world consumer behavior and macroeconomic factors like GDP per capita.

### 🎯 Objectives

- **Analyze global fuel price differences** and see what a "normal" price looks like.
- **Study the relationship between wealth (GDP) and fuel pricing** to see if rich countries pay more.
- **Measure fuel affordability across countries** to find out who faces the real financial burden.
- **Identify high-consumption regions** and isolate data anomalies that trick standard computer algorithms.

---

## 🚀 The Data Journey (Step-by-Step)

### Step 1: Finding "Normal" Gas Prices & Exposing the Data Outlier

To begin, the distribution of global fuel prices per liter was plotted alongside a scatter plot matching national wealth against pump prices. An immediate, massive data error warped both charts.

#### ❌ The Raw Data (Before Cleaning)

| Initial Fuel Price Distribution                                      | Initial GDP vs Fuel Price Scatter Plot                     |
| -------------------------------------------------------------------- | ---------------------------------------------------------- |
| ![Fuel Price Distribution](./images/Fuel%20Price%20Distribution.png) | ![GDP vs Fuel Price](./images/GDP%20vs%20Fuel%20Price.png) |

- **The Stretched Scale:** Notice how a single data point sitting out past **$14.00** completely squishes the rest of the data, compressing the charts and hiding the real trends.
- **The Culprit:** That lone $14.00+ dot is **North Korea**.

> ### 🕵️‍♂️ The Analyst's Diagnostic: The North Korea Currency Trap
>
> Initial visualization revealed an extreme outlier for North Korea, with fuel prices reported near $14 per liter. Because this value was substantially outside the distribution of other observations and may reflect reporting limitations or data quality issues, it was excluded from the final visualization to improve interpretability of the broader trend between GDP per capita and fuel prices.
>
> In closed economies, automated web scrapers often pull local fuel prices and apply an artificial _official government exchange rate_ to turn local currency into US dollars, rather than using the _real parallel market exchange rate_. This inflates the final USD calculation by orders of magnitude.

#### 🌟 The Corrected Data (After Cleaning)

By dropping the corrupted North Korea data point, the charts automatically recalibrated, stretching the axes back out to reveal a highly readable, accurate view of global fuel trends.

| Cleaned Fuel Price Distribution                                                    | Cleaned GDP vs Fuel Price Scatter Plot                                   |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| ![Fuel Price Distribution Clean](./images/Fuel%20Price%20Distribution%20Clean.png) | ![GDP vs Fuel Price Clean](./images/GDP%20vs%20Fuel%20Price%20Clean.png) |

- **The Real Distribution:** With the outlier removed, a clean, natural distribution emerges where most nations center right around a global baseline of **$1.00 to $2.00 a liter**.
- **The Visible Trend:** The scatter plot now reveals the actual data landscape, proving visually that countries are tightly clustered between $0.50 and $2.50 across all brackets of wealth.

---

### Step 2: Big Countries vs. Small Countries (The Size Problem)

Next, wealth was plotted against total daily oil use to see if richer countries inherently consume more volume.

![GDP vs Oil Consumption](./images/GDP%20vs%20Oil%20Consumption.png)

- **The Squished Chart:** Almost every country is squished flat along the bottom axis, while two massive towers shoot straight up into the sky.
- **The Monsters:** Those two towers are **China** and the **United States**.

To understand just how much space they occupy, the top absolute oil users were isolated into a ranked bar chart:

![Top 10 Oil Consuming Countries](./images/Top%2010%20Oil%20Consuming%20Countries.png)

- **The Takeaway:** The US (~20 million barrels a day) and China (~13 million barrels) are in a league of their own. They burn more oil than the next 8 largest countries _combined_. Because they are so huge, they completely break the scale of a standard scatter plot, making smaller countries look like they use zero oil.

---

### Step 3: Do Rich Countries Pay More For Gas? (Connecting the Dots)

A mathematical "Cheat Sheet" called a Correlation Matrix Heatmap was generated to see which variables move together. **Blue** means they are tightly linked, **Orange** means they move in opposite directions, and **White** means they have no linear relationship.

![Correlation Matrix](./images/Correlation%20Matrix.png)

- **The Big Discovery:** Look at the box where `GDP Per Capita` (wealth) meets `Price Per Liter`. It is almost completely white ($r \approx 0.0$). This proves that **being a rich country does not mean you have expensive gas**. Prices are decided by local politicians (discounts vs. taxes), not by how much money a country has.
- **Cleaning Redundant Data:** The dark blue squares show things that are identical (like Gallons vs. Liters, or Daily Consumption vs. World Share). These redundant columns may be removed in future machine learning tasks to simplify the dataset and avoid unnecessary feature duplication.

---

### Step 4: Paychecks vs. Gas Pumps (Who can actually afford it?)

Since wealth doesn't dictate the pump price, a new column was feature-engineered: the **Fuel Affordability Index**. This calculates: _"How many liters of gas can a citizen actually buy with their average paycheck?"_

![Most Fuel Affordable Countries](./images/Most%20Fuel%20Affordable%20Countries.png)

This chart shows two totally different ways to make gas "affordable":

1.  **The Discount Strategy (Left Side):** Places like Venezuela, Libya, and Kuwait aren't necessarily super rich, but their governments own massive oil wells and subsidize gas to make it practically free for citizens (Venezuela's subsidy is so high it breaks the chart scale).
2.  **The Big Wallet Strategy (Right Side):** Places like the US and Luxembourg don't have free gas, but their citizens earn high average incomes, giving them massive purchasing leverage over global market rates.

---

### Step 5: Mapping the World (And how bad data breaks maps)

Next, these data points were translated onto global choropleth maps to study geographical patterns and visual limitations.

| Global Fuel Prices                                                                 | Global Fuel Affordability Index                                                        |
| ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| ![Global Fuel Prices](<./images/Global%20Fuel%20Prices%20(USD%20per%20Liter).png>) | ![Global Fuel Affordability Index](./images/Global%20Fuel%20Affordability%20Index.png) |

- **The "Washed Out" Map Illusion:** Notice how the fuel price map is almost entirely one uniform peach color, and the affordability map is mostly blank white except for Venezuela.

| Global GDP Per Capita (Wealth)                                                              | Global Fuel Consumption Level (Oil Use)                                            |
| ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| ![Global Fuel GDP Per Capita](<./images/Global%20Fuel%20GDP%20Per%20Capita%20(USD%20).png>) | ![Global Fuel Consumption Level](./images/Global%20Fuel%20Consumption%20Level.png) |

- **The Population Illusion:** Look at regions like **India, China, Brazil, and Russia**. On the wealth map (`Global Fuel GDP Per Capita (USD ).png`), they are pale white/pink, meaning their average citizen's income is relatively low. But on the oil use map (`Global Fuel Consumption Level.png`), they are painted bright **Blue (High Consumption)** right alongside the wealthiest nations.
- **The Behind-the-Scenes Reason:** This happens because the consumption map tracks _Total National Volumetric Use_, not per-person use. Highly populated, developing nations require massive amounts of total fuel to power their factories and transport systems, pushing them into the "High" bucket, even though their individual citizens have much lower purchasing power.
- **The Only True Exception:** **Sub-Saharan Africa** remains consistently low on both maps (pale on the wealth map, green/orange on the consumption map), showing the early stages of industrial infrastructure development.

---

### Step 6: Overcoming a Sneaky Math Glitch (The Aggregation Trap)

Finally, countries were grouped into three buckets based on their oil use (Low, Medium, and High) to see if massive energy buyers get a "bulk discount" on unit prices.

#### ❌ The Glitch (Using Sum) vs. ✅ The Fix (Using Average)

| Erroneous Cumulative Sum                                                                 | Corrected Average (Mean)                                                                               |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| ![Fuel Price by Consumption Level](./images/Fuel%20Price%20by%20Consumption%20Level.png) | ![Fuel Price by Consumption Level Fixed](./images/Fuel%20Price%20by%20Consumption%20Level%20Fixed.png) |

- **The Glitch:** The first chart (`Fuel Price by Consumption Level.png`) incorrectly implies that a single liter of gas costs an impossible **$100+** in low-consumption countries.
- **The Reason:** The plotting software defaulted to a cumulative `SUM` instead of an `AVERAGE`. Because there are far more small, low-consumption nations in the dataset than industrial giants, adding all their individual unit prices together created a misleadingly massive bar.
- **The Fix:** By rewriting the code to use `mean`, the updated chart (`Fuel Price by Consumption Level Fixed.png`) calculates the true average unit cost, bringing the Y-axis back to reality.

> ### 🧠 The Real Business Insight
>
> Look at how flat those corrected bars are! On average, a liter of gas costs around **$1.35 to $1.50** regardless of how much oil a country consumes.
>
> This tells us that oil is the ultimate global commodity equalizer. Even if a country scales up its infrastructure and buys in massive volumes (High Consumption), it doesn't get a market "bulk discount." Everyone plays on the same global pricing field, proving that domestic taxes and political subsidies are the only real ways to move the needle at the pump.

---

## 💡 The Final Big Takeaways

1.  **The United States Energy Paradox:** The United States occupies a unique economic position. It is the only nation on Earth to simultaneously rank in the Top 10 for absolute consumption volume and Top 10 for individual affordability. Because gas feels cheap to the average American paycheck, there is very little consumer friction to stop driving large, gas-powered vehicles.
2.  **Energy Inequality is Real:** Because retail fuel costs are bound to global commodity markets rather than local income scales, a citizen in a developing nation frequently pays the exact same absolute dollar value per liter as a citizen in a highly developed Western nation. This transforms standard fuel pricing into a primary driver of geographic energy inequality.
