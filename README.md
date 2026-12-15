# Ziead Kaddoura

Undergraduate in Geospatial Data Science at the University of Toronto Mississauga, with minors in Computer Science and Mathematical Sciences.

My research interests are spatial statistics, uncertainty quantification and remote sensing, with applications to cities and land use.

[Website](https://zieadkaddoura.dev) · [LinkedIn](https://www.linkedin.com/in/ziead-kaddoura/)

<p align="center">
  <a href="https://zieadkaddoura.dev/projects/milton/map/"><img src="figures/milton.gif" width="760" alt="Animated map of Milton, Ontario in 2005, 2015 and 2025: farmland turning into urban land reaches 43.5 mapped square kilometres by 2025"></a>
  <br><sub><b><a href="https://zieadkaddoura.dev/projects/milton/map/">Explore the interactive map</a></b>: move through 20 years, zoom in, and click any point to see what the land was. Areas are mapped (pixel counts); error-adjusted estimates are below.</sub>
</p>

<p align="center">
  <a href="https://zieadkaddoura.dev/projects/toronto-heat/map/"><img src="figures/heat.png" width="49%" alt="Map of summer surface heat in Toronto's 158 neighbourhoods; its correlation with low-income share is 0.07"></a>
  <a href="https://zieadkaddoura.dev/projects/bike-share/map/"><img src="figures/bike.gif" width="49%" alt="Animated map of Bike Share Toronto trips each July from 2019 to 2025, concentrated downtown"></a>
  <br><sub><b><a href="https://zieadkaddoura.dev/projects/toronto-heat/map/">Toronto surface heat</a></b>: 31 satellite passes, in 3D or by 30 m pixel. <b><a href="https://zieadkaddoura.dev/projects/bike-share/map/">Bike Share Toronto</a></b>: 33.9 million trips, month by month.</sub>
</p>

## Selected research

### Income and surface heat in Toronto
Spatial error models and spatially blocked cross-validation across 158 neighbourhoods, using 31 Landsat passes. Income alone is nearly uncorrelated with surface heat (r = 0.07). Accounting for spatial dependence roughly halves the estimated income effect, and blocked validation lowers R² from 0.84 to 0.70.

[Repository](https://github.com/zieadk/toronto-urban-heat-income) · [Interactive map](https://zieadkaddoura.dev/projects/toronto-heat/map/) · [Project page](https://zieadkaddoura.dev/projects/toronto-heat/)

<details>
<summary>Design and limitations</summary>

- **Question.** Are lower-income neighbourhoods hotter in summer, and can income and built form predict that heat?
- **Design.** OLS residuals were strongly clustered (Moran's I = 0.59), so inference uses a spatial error model. Whole contiguous blocks are held out in validation.
- **Main limitation.** The income effect is small and does not survive every specification. Satellites measure surfaces, not the air people feel.

</details>

### Farmland loss in Milton, Ontario, 2005–2025
Landsat land cover classification with a design-based accuracy assessment. Error-adjusted estimates put urban area in 2025 at 97 ± 23 km² (95% CI), compared with 71 km² from pixel counts.

[Repository](https://github.com/zieadk/milton-farmland-loss) · [Interactive map](https://zieadkaddoura.dev/projects/milton/map/) · [Project page](https://zieadkaddoura.dev/projects/milton/)

<details>
<summary>Design and limitations</summary>

- **Question.** How much farmland became urban, where, and how sure can we be?
- **Design.** 250 stratified random validation points per year, error-adjusted areas with 95% intervals (Olofsson et al. 2014), and McNemar's test between classifiers.
- **Main limitation.** Overall accuracy was 71% to 80%. The maps show conversion speeding up after 2015, but the error-adjusted areas do not confirm it.

</details>

### Bike share demand in space and time, Toronto, 2019–2025
Emerging hot spot analysis, clustered regression and difference-in-differences on 33.9 million trips. Suburban stations record 84% fewer trips per day than downtown stations, and 57% fewer after adjusting for local factors. New bike lanes had no detectable effect on nearby stations.

[Repository](https://github.com/zieadk/toronto-bike-share-space-time) · [Interactive map](https://zieadkaddoura.dev/projects/bike-share/map/) · [Project page](https://zieadkaddoura.dev/projects/bike-share/)

<details>
<summary>Design and limitations</summary>

- **Question.** Do suburban stations follow the same demand patterns as downtown ones, and what explains the gap?
- **Design.** Log-linear regression on 5,056 station-years with errors clustered by station, and difference-in-differences around seven bike lane installations.
- **Main limitation.** Residuals are still spatially clustered (Moran's I = 0.31 in 2024), and the bike lane test has low power.

</details>

### Explainable anti-money-laundering detection
Isolation Forests with SHAP attributions and retrieval-augmented explanations for 61,410 synthetic customers. Second place of 90 teams, IMI Big Data & AI Competition 2025–26, in collaboration with Scotiabank.

[Repository](https://github.com/alimxhamed4813/ScotiaBank-Competition-Team-23) · [Project page](https://zieadkaddoura.dev/projects/aml/)

---

These are group projects. Each course project repository lists the team and my contribution.
