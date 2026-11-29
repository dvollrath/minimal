---
title: "Chapter 14: Building growth"
chapter: 14
slug: 14-capital
---

Data on capital stocks is from [Organization for Economic Co-operation and Development (2025)](#ref-oecd) non-financial assets data series, and I use the word “capital” for these fixed assets to stay consistent with typical usage in economics. Tangible capital is composed of dwellings, other buildings (which includes commercial space), machinery, and cultivated biological resources. I exclude the last item from any calculations. Intangible capital includes mineral exploration (proved resources that are unexploited), computer software, copyrighted material, and a measure of R&D stocks. I use the combined measure of these to measure intangibles. The nominal value of the capital is divided by nominal GDP in the same year to measure the capital to GDP ratio in the figure. Data on gross fixed capital formation is from the same source, with the same definitions of capital types.

The implied rates of depreciation come from the following accumulation relationship for capital type $$j$$,

$$
g_{Kj} = \frac{I_j}{K_j} - \delta_j, \tag{A.32}
$$

where $$I_j$$ is gross capital formation, $$K_j$$ is the existing stock, and $$\delta_j$$ is the depreciation rate. For tangibles the ratio $$I_j/K_j$$ is around 0.065, while for intangibles $$I_j/K_j$$ is around 0.20. The size of the two stocks stays about the same ratio over time, so $$g_{K,Tan} \approx g_{K,Intan}$$. This implies that

$$
0.065 - \delta_{Tan} \approx 0.20 - \delta_{Intan} \tag{A.33}
$$

or that the difference in depreciation rates is $$\delta_{Intan} - \delta_{Tan} \approx 0.135$$. If tangibles depreciate at the rate 0.03, then intangibles do at around 0.165, or 16.5%. Those are all approximations, hence the ranges reported in the text.

Two primary references regarding the importance of intangibles are [Corrado, Hulten, and Sichel (2005)](#ref-chs2005) and [Corrado, Hulten, and Sichel (2009)](#ref-chs2009). [Haskel and Westlake (2017)](#ref-hw2017) is a readable description of the issues associated with measuring intangibles and the differences that kind of capital creates in an economy with regulations and policies framed around tangible capital. [Haskel and Westlake (2022)](#ref-hw2022) expands on this and discusses how better policies surrounding intangibles can support economic growth. The estimate that an expanded definition ointangible capital formation is around the size of non-residential structure plus machinery formation is from [Corrado (2024)](#ref-corrado2024).

The housing data is also from the [Organization for Economic Co-operation and Development (2025)](#ref-oecd), which reports separate data on rental prices and house prices. I normalize the series by regressing the raw data on the measure of relative GDP per capita, removing country fixed effects, and then using that estimate to normalize the series. More formally, I run the following regression:

$$
h_{jt} = \alpha + \beta y_{jt} + \varepsilon_{jt}
$$

where $$h_{jt}$$ is the de-meaned (by country) measure of the raw housing price index divided in country $$j$$ for year $$t$$. $$y_{jt}$$ is the de-meaned (by country) relative GDP per capita for the same. Using those estimation results I rescale the data so that the modified value of $$h_{jt}$$ is

$$
\hat{h}_{jt} = h_{jt} + 100 - \hat{\alpha} - 2\times \hat{\beta} \tag{A.34}
$$

so that when $$y_{jt} = 2$$ it is that $$\hat{h}_{jt} = 100$$.

[Goolsbee and Syverson (2022)](#ref-gs2022) examined why construction productivity was so low in the United States. [Garcia and Molloy (2023)](#ref-gm2023) and [Garcia and Molloy (2025)](#ref-gm2025) work through several more narrow categories of housing to establish that measurement error was not the issue. In both cases, the measurement error they are concerned with is the price deflator used for construction. Real output of construction reported by the Bureau of Economic Analysis in the United States or other national statistical agencies takes the form of $$Q = PY / P$$, where $$Q$$ is the measure of real output, $$PY$$ is nominal spending, and $$P$$ is a price index or deflator. If the measure of $$P$$ is over-estimated, then $$Q$$ will be under-estimated. What these authors do is try to examine series of actual data on $$Q$$ (e.g. number of square foot built) and compare that to the measure of $$Q$$ obtained using the $$PY/P$$ formula. The price deflator is probably somewhat over-estimated, but not enough to change the conclusion that real output per construction worker fell.

[D'Amico et al. (2024)](#ref-dggkp2024) attribute the slump in construction productivity to land-use regulations, noting both the rise of them in general after around 1980 and the heterogeneity of them across regions and cities. They cite additional evidence that rising costs of housing are associated with higher land costs and not higher construction costs, per se, despite the low productivity growth rate of construction. That implies additional restrictions like zoning or other regulation creating higher prices.

## References

<ul class="prosperity-references">
  <li id="ref-chs2005">Corrado, Carol, Charles Hulten, and Daniel Sichel (2005). "Measuring Capital and Technology: An Expanded Framework." In <em>Measuring Capital in the New Economy</em>, pp. 11– 46. National Bureau of Economic Research, Inc. <a href="https://ideas.repec.org/h/nbr/nberch/0202.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/h/nbr/nberch/0202.html</a></li>
  <li id="ref-chs2009">Corrado, Carol, Charles Hulten, and Daniel Sichel (2009). "Intangible Capital And U.S. Economic Growth." <em>Review of Income and Wealth</em> 55(3), pp. 661– 685. <a href="https://ideas.repec.org/a/bla/revinw/v55y2009i3p661-685.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/bla/revinw/v55y2009i3p661-685.html</a></li>
  <li id="ref-corrado2024">Corrado, Carol (2024). "Intangible Investment: What It Is and Why It Matters." In Reinsdorf, Marshall B. and Louise Sheiner (eds.), <em>The Measures of Economies: Measuring Productivity in an Age of Technological Change</em>, pp. 89– 140. University of Chicago Press.</li>
  <li id="ref-dggkp2024">D'Amico, Leonardo, Edward L. Glaeser, Joseph Gyourko, William R. Kerr, and Giacomo A.M. Ponzetto (2024). "Why Has Construction Productivity Stagnated? The Role of Land-Use Regulation." <a href="https://ideas.repec.org/p/nbr/nberwo/33188.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/p/nbr/nberwo/33188.html</a></li>
  <li id="ref-gm2023">Garcia, Daniel and Raven Molloy (2023). "Can Measurement Error Explain Slow Productivity Growth in Construction?." <a href="https://ideas.repec.org/p/fip/fedgfe/96651.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/p/fip/fedgfe/96651.html</a></li>
  <li id="ref-gm2025">Garcia, Daniel and Raven Molloy (2025). "Reexamining lackluster productivity growth in construction." <em>Regional Science and Urban Economics</em> 113(C). <a href="https://ideas.repec.org/a/eee/regeco/v113y2025ics0166046225000249.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/eee/regeco/v113y2025ics0166046225000249.html</a></li>
  <li id="ref-gs2022">Goolsbee, Austan and Chad Syverson (2022). "The Strange and Awful Path of Productivity in the US Construction Sector." In <em>Technology, Productivity, and Economic Growth</em>, pp. 119– 138. National Bureau of Economic Research, Inc. <a href="https://ideas.repec.org/h/nbr/nberch/14735.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/h/nbr/nberch/14735.html</a></li>
  <li id="ref-hw2017">Haskel, Jonathan and Stian Westlake (2017). <em>Capitalism without capital: The rise of the intangible economy</em>. Princeton University Press.</li>
  <li id="ref-hw2022">Haskel, Jonathan and Stian Westlake (2022). <em>Restarting the future: How to fix the intangible economy</em>. Princeton University Press.</li>
  <li id="ref-oecd">Organization for Economic Co-operation and Development (2025). "OECD Data Explorer." <a href="https://data-explorer.oecd.org/" target="_blank" rel="noopener noreferrer">https://data-explorer.oecd.org/</a></li>
</ul>
