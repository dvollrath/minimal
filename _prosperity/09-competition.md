---
title: "Chapter 9: Concentration and competition"
chapter: 9
slug: 09-competition
---

Thomas Holmes and James Schmitz Jr. have written extensively on the nature of competition and how to measure it, but I relied mainly on [Holmes and Schmitz (2010)](#ref-holmesschmitz2010). I am abusing their work in the sense that I'm still looking at economy-wide measures to assess competition, but if one examines the individual case studies in that paper, the common thread is always a change in entry of some sort.

The evidence on concentration trends is from [Autor, Patterson, and Van Reenen (2023)](#ref-apvr2023), while [Rossi-Hansberg, Sarte, and Trachter (2021)](#ref-rhst2021) found the slight differences in how local concentration compared to national concentration. They use U.S. National Establishment Time Series (NETS) dataset, and the possible issue is that this has less coverage of firms than the firm census material that [Autor, Patterson, and Van Reenen (2023)](#ref-apvr2023) use. [Smith and Ocampo (2025)](#ref-smithocampo2025) look just at retail establishments, but this also is derived from a census of firms.

To get an understanding of the concentration measures, think of looking at a single industry (e.g. pet stores) where there are $$J$$ total firms, and they operate in any of $$I$$ different local markets. Someone like PetCo might operate in most or all of the $$I$$ markets, while a mom-and-pop pet store might only operate in a single one. Regardless, the sales share of firm $$j$$ in location $$i$$ is

$$
s_{ij} = \frac{sale_{ij}}{\sum_{j \in J}  sale_{ij}}.
$$

Let the sales in location $$i$$ relative to sales in the entire economy be

$$
w_i = \frac{\sum_{j \in J} sale_{ij}}{\sum_{i \in I} \sum_{j \in J}  sale_{ij}} \tag{A.27}
$$

and then firm $$j$$'s share of total sales in the economy is

$$
s_{j} = \sum_{i \in I} w_i s_{ij}
$$

or a weighted sum of their local sales shares, where the weights are the size of the local markets.

To measure concentration a Herfindahl index ($$HHI$$) is employed. National concentration is

$$
HHI = \sum_{j \in J} s_j^2.
$$

The higher is the $$HHI$$, the more concentrated are sales, and the $$HHI$$ runs between $$1/J$$ and one. If $$J$$ is very big (thousands or millions) and each firm has an equally small share $$s_j = 1/J$$, then the $$HHI$$ goes towards zero. But if there is one firm that does all the sales with $$s_j = 1$$ and all the other sales shares are zero, then the $$HHI$$ is equal to one. The $$HHI$$ for a local market is

$$
HHI_i = \sum_{j \in J} s_{ij}^2.
$$

A simple numerical case can make the relationship, or lack of relationship, between $$HHI$$ and $$HHI_i$$ easier to see. Assume that there are only two firms, and each is the only firm working in half of the locations, and each location is equal sized. Then these firms each account for half of all sales, and the national level $$HHI$$ is $$0.5^2 + 0.5^2 = 0.5$$. At any particular local level, the $$HHI_i$$ is $$1.0^2 + 0^2 = 1$$, meaning local markets are very concentrated but the national market is not. Now, through some change in market structure, technology, or policy let these firms enter each other's local markets, and within each local market they split the sales. The local indices $$HHI_i$$ are now $$0.5^2 + 0.5^2 = 0.5$$ while the national index, $$HHI$$, is still $$0.5^2 + 0.5^2 = 0.5$$. National concentration did not change at all while local concentration fell. It is quite possible for national concentration to stay the same (or fall or rise) while local concentration measures change (or stay the same).

The measurement of economic profits is based on the [De Loecker, Eeckhout, and Unger (2020)](#ref-dleu2020) methodology and uses the same data from Compustat ([Wharton Research Data Service, 2025](#ref-compustat)). Profits for a firm $$j$$ (in a given year and country) are defined as

$$
\pi_j = sales_j - cogs_j - sga_j - kexp_j
$$

where $$sales$$ are firm revenues, $$cogs$$ are cost of goods sold, $$sga$$ is selling, general, and administrative costs, and $$kexp$$ are capital expenses. The first three come directly from firm records in Compustat, but $$kexp$$ requires some work. This is calculated as

$$
kexp_j = ppent_j \times R
$$

where $$ppent$$ is the net value of property, plant, and equipment reported by firm $$j$$. The value of $$R$$ is the rental rate on capital. There are various approaches to this including user cost formulas that work off of firm first-order conditions and assumptions about how capital markets work. Given $$kexp_j$$ the profit *rate* is

$$
\frac{\pi_j}{sales_j}.
$$

For the figures in the chapter I simply set $$R = 0.10$$. I have experimented with more complicated formulas that leverage information on interest rates and expected depreciation and they do not change the overall pattern of results here, while at times creating wild fluctuations in values in specific countries and years. There are a few reasons I don't think this is something to be worried about. First, if you prefer a different choice of $$R$$ this will shift up or down the profit rate, but it does not change the patterns with respect to GDP per capita or sales share.

Second, almost any more sophisticated system for setting $$R$$ would use information at the country/year or possibly country/year/industry level, barring some additional information on firm-specific rental rates. Figure 9.3 has removed country, industry, and year fixed effects from the data, so if there were systemic differences at any of those levels, they would not change the results. Figure 9.1 has country and industry fixed effects removed, leaving the possibility that there are changes in rental rates over time biasing the averages.

<figure class="prosperity-figure" id="fig-global-alternative-profits">
  <img src="/assets/images/prosperity/Rich-App9-Fig1.png" alt="Economic profits at the firm level using alternative user cost">
  <figcaption><strong>Figure A.3: Economic profits at the firm level using alternative user cost</strong></figcaption>
  <p class="figure-notes">Note: Data from <a href="#ref-compustat">Wharton Research Data Service (2025)</a> and author's calculations, following methodology from <a href="#ref-dleu2020">De Loecker, Eeckhout, and Unger (2020)</a>. Raw country and industry averages have been removed.</p>
</figure>

As a last assessment of this, I used country-level information on rates of return and inflation from [Jordà et al. (2019)](#ref-okkst2019) to calculate a user cost of capital for each country/year, so that

$$
R_{it} = risk_{it} - inf_{it} + depr \tag{A.28}
$$

where $$risk_{it}$$ is the risky return to assets (“risky_tr”) reported by [Jordà et al. (2019)](#ref-okkst2019), and which I use in place of a nominal interest rate because these their cost of capital is related to the expected return on risky assets and the nominal bond rate reported may not be applicable. Inflation is measured as the percent change in the CPI from period $$t$$ to period $$t+1$$, and the depreciation rate is set to 5% in all country/years due to a lack of any other information. $$R_{it}$$ is then used to calculated $$kexp$$ for each firm in that country/year.

[Figure A.3](/prosperity/09-competition/#fig-global-alternative-profits) plots the relationship of economic profits under this assumption against GDP per capita. This is noisier, but retains the overall outcome that economic profits were higher in richer places.

## References

<ul class="prosperity-references">
  <li id="ref-apvr2023">Autor, David, Christina Patterson, and John Van Reenen (2023). "Local and National Concentration Trends in Jobs and Sales: The Role of Structural Transformation." <a href="http://www.nber.org/papers/w31130" target="_blank" rel="noopener noreferrer">http://www.nber.org/papers/w31130</a></li>
  <li id="ref-dleu2020">De Loecker, Jan Eeckhout, and Gabriel Unger (2020). "The Rise of Market Power and the Macroeconomic Implications [``Econometric Tools for Analyzing Market Outcomes&#x27;&#x27;]." <em>The Quarterly Journal of Economics</em> 135(2), pp. 561– 644. <a href="https://ideas.repec.org/a/oup/qjecon/v135y2020i2p561-644..html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/oup/qjecon/v135y2020i2p561-644..html</a></li>
  <li id="ref-holmesschmitz2010">Holmes, Thomas J. and James A. Schmitz (2010). "Competition and Productivity: A Review of Evidence." <em>Annual Review of Economics</em> 2(1), pp. 619– 642. <a href="https://ideas.repec.org/a/anr/reveco/v2y2010p619-642.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/anr/reveco/v2y2010p619-642.html</a></li>
  <li id="ref-okkst2019">Jordà, Òscar, Katharina Knoll, Dmitry Kuvshinov, Moritz Schularick, and Alan M Taylor (2019). "The Rate of Return on Everything, 1870–2015*." <em>The Quarterly Journal of Economics</em>. <a href="https://doi.org/10.1093/qje/qjz012" target="_blank" rel="noopener noreferrer">https://doi.org/10.1093/qje/qjz012</a></li>
  <li id="ref-rhst2021">Rossi-Hansberg, Esteban, Pierre-Daniel Sarte, and Nicholas Trachter (2021). "Diverging Trends in National and Local Concentration." <em>NBER Macroeconomics Annual</em> 35(1), pp. 115– 150. <a href="https://ideas.repec.org/a/ucp/macann/doi10.1086-712317.html" target="_blank" rel="noopener noreferrer">https://ideas.repec.org/a/ucp/macann/doi10.1086-712317.html</a></li>
  <li id="ref-smithocampo2025">Smith, Dominic A. and Sergio Ocampo (2025). "The Evolution of US Retail Concentration." <em>American Economic Journal: Macroeconomics</em> 17(1), pp. 71– 101. <a href="https://www.aeaweb.org/articles?id=10.1257/mac.20220249" target="_blank" rel="noopener noreferrer">https://www.aeaweb.org/articles?id=10.1257/mac.20220249</a></li>
  <li id="ref-compustat">Wharton Research Data Service (2025). "Compustat Fundamentals Annual." <a href="https://wrds-web.wharton.upenn.edu/wrds/" target="_blank" rel="noopener noreferrer">https://wrds-web.wharton.upenn.edu/wrds/</a></li>
</ul>
