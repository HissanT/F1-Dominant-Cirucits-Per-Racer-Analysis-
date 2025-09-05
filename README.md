# F1 Driver Performance Analysis

##  Project Overview
This project analyzes Formula 1 drivers’ performance across races to evaluate consistency, dominance, and head-to-head comparisons.  
It combines **lap-by-lap points** with **grid/finish/pole data** to generate a balanced metric of driver performance per Grand Prix.

The key idea:  
- **Lap Data (race performance)** → avg points per GP based on laps completed and positions.  
- **Grid/Finish/Pole Data (results performance)** → avg points per GP based on starting grid, finishing order, pole positions, and race delta.  
- **Final Weighted Score** → both combined at **50/50 weight**, normalized so one doesn’t overpower the other.

---

## 🛠️ Data Sources
- `df_laptimes.csv` → lap positions per driver per race  
- `df_results.csv` → race finishing order, starting grid, pole data  
- Dictionaries mapping:
  - `driver_map`: driverId → driverName  
  - `race_map`: raceId → raceName  

---

##  Pipeline

### 1. Lap Data → `drivers`
- For each lap:  
  - Points = `21 - position`  
  - Aggregated by `(driver, race)`  
- Average across laps → `drivers[driver][race]`

### 2. Results Data → `avg_gp_per_driver`
- For each race result:  
  - Base points: `(21 - finish) * 3`  
  - Grid bonus: `(21 - grid)`  
  - Pole bonus: `+10 if grid == 1`  
  - Delta bonus: `+2 * clamp(grid - finish, -5..5)`  
- Stored per `(driver, race)` as a list → averaged later

### 3. Normalize & Combine → `final_dict`
- Normalize both dicts (0–1 range)  
- Combine with equal weight:

## How It Works (in plain words)

Instead of relying only on race wins, I looked at two different angles of performance:

1. **Lap-by-lap performance**

   * Every lap, drivers earn points depending on their position.
   * These add up and average out per race.
   * This captures consistency: you can’t hide across 50+ laps.

2. **Grid-to-finish performance**

   * Points based on starting grid, finishing order, and pole position.
   * Extra rewards for climbing through the field, or holding onto pole.
   * This captures execution: how well did you maximize your weekend?

3. **Bringing them together**

   * Both are normalized so one doesn’t overpower the other.
   * Weighted 50/50 — because dominance on Sunday matters as much as consistency lap after lap.
   * The result: a balanced score for every driver at every GP.

---

## What I Learned Along the Way

* **Normalization matters.** At first, results data dwarfed lap data. Without scaling, the “50/50” split was fake.  
* **Race count bias is real.** Drivers with more GPs seemed inflated until I fixed it by averaging properly per race.  
* **Simplicity wins.** I began with overly complex loops. Slowly I realized: `dicts`, `setdefault`, and `groupby` are powerful enough if used cleanly.  
* **Details matter.** Skipping `"id"` fields, dropping `grid=0` results, clamping deltas — all those tiny adjustments made the output *fairer*.  

## Closing Thoughts

This project was never meant to be the “official” way to measure greatness. But it taught me how to ask the right questions, test different methods, and build something that felt fair.  

If you’ve read this far, I hope you take away not just the code, but the **process** — the way messy data slowly turned into meaningful insights.  

For me, that’s the real win.
