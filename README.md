# sparkta2 example site

View the live site: <https://ericabooth.github.io/Sparkta2_Example_Site/>

The page shows 18 interactive maps and charts that [`sparkta2`](https://github.com/ericabooth/sparkta2-stata-public) wrote from Stata. The numbers on it are made up for demonstration.

This command draws a two-variable map of Texas counties with a search box and saves it as one HTML file:

```stata
sparkta2 uninsured_rate poverty_rate, id(fips) type(bivariate) search export("map.html")
```

<img src="images/two_variable_map.png" width="720" alt="A two-variable map of Texas counties, poverty by uninsured rate, with a search box, filters, and range sliders on the left">

<img src="images/six_outputs.png" width="900" alt="Six kinds of sparkta2 output: a hexagon map, a county map with region outlines, a donut chart, a diverging bar chart, a bar chart, and a line chart">

`build_v080_demos.do` rebuilds sections 13 to 18 of the page.
